# Numerics

Project Neo is checked against llama.cpp rather than trusted. This page says what precision is used where, and what has
been verified.

## Precision

- **Weights are used exactly as stored.** Dequantization matches llama.cpp bit for bit for every type in the files. Where the engine keeps them in another order in VRAM, every
  value is compared at load.
- **K/V cache**: int8 (`q8_0` blocks, Hadamard-rotated like llama.cpp's `q8_0` cache).
- **Single-token decode, decode experts, attention and the GDN state**: fp32 activations and fp32 accumulation.
- **Prompt reading** (windows of 17+ tokens), quantized matrices including experts: half2 by default, chosen after quality
  gates; `NEO_GEMM_H2=0` restores the fp32 GEMM. BF16/F32 matrices stay fp32. What is fp16:
  - the weights as `d*q - m` with `q` an exact fp16 integer (`|q| <= 128`; every value of every matrix is checked at load);
  - the activations, scaled per (row, 256-value block) by a power of two into [8, 16);
  - partial sums of products, flushed to fp32 (the bound keeps every partial below 32768).

  Scales, K-quant mins (fp32 activation sums), the per-256 rescale, split-K and the outputs stay fp32. The basic
  kernel, k_gemmN, groups the fp16 partials by k pairs: a half2 accumulator holds one output, its low half the even k,
  its high half the odd k, each half at most 16 products (flushed every 32 k; every 16 k for Q6_K, IQ2_XS, IQ2_S,
  IQ1_M), then `acc += (d 2^-s) (lo + hi)` in fp32. The newer kernels below keep these partial sums.
- **Verify windows of 2-16 tokens** (drafting), dense matrices (Q8_0, Q4_K, Q5_K, Q6_K, IQ4_XS): half2 by default, chosen
  after quality gates; `NEO_HALF2=0` restores fp32. What is fp16:
  - the activations, scaled per (column, 256-value block) by a power of two so the block's largest |x| is in [32, 64);
  - per lane, fp16 partial sums of products for every 8-weight group (bounded below 32768). Since 0.7.0 the lane-sliced
    matrices add two 8-value groups into one fp16 partial, 16 products, before the fp32 conversion
    ([below](#070-16-product-partial-sums-h16)).

  The weights decode exactly to fp16 integers. Block scales, Q4_K/Q5_K mins (with fp32 activation sums), the sums across
  lanes and the row sums stay fp32.

## 1.2.0: the same sums in another order

1.2.0's faster kernels add the same products, in the same precision, in another order in places: when one card writes, and in the steps of 7,168 tokens in which two linked cards read for one conversation. So the last bits of a sum
can differ from 1.1.0's, and conversations stored by such a setup are read again once. Two linked cards with several slots give the same bits as 1.1.0. Nothing went to a lower precision.

## 1.0.0: two cards as one

Two linked cards each compute their half of every sum and add the halves in fp32, so the numbers are rounded in another order than on one card. Their kernels for writing also take products in
fp16 pairs where one card's use fp32: in the expert halves always, and in the 4 to 6 bit matrices for drafting windows of 3 tokens or more (2 with several slots). A quant is exact in fp16, the activations are scaled per 256 values by a power of
two, and 16 or 32 products are added before the sum goes on in fp32. Perplexity on the same tokens, chunks of 512 / one chunk of 32,768:

| | one card, code | two cards, code | one card, documentation | two cards, documentation |
| --- | ---: | ---: | ---: | ---: |
| IQ3_XXS | 2.2014 / 1.4210 | 2.1985 / 1.4218 | 3.3893 / 2.2982 | 3.3932 / 2.2974 |
| Swift IQ3_XXS | 2.1832 / 1.4193 | 2.1820 / 1.4174 | 3.3216 / 2.2958 | 3.3204 / 2.2938 |
| IQ2_S | 2.1933 / 1.4390 | 2.1959 / 1.4391 | 3.4951 / 2.3291 | 3.4927 / 2.3298 |

The differences go both ways and are at most 0.14%. Conversations next to each other on two cards do not change each other's answers by a bit, as on one card. `NEO_HALF=0 NEO_LS_WIN=0` takes the general kernels. **One card's
kernels are not touched by any of this.**

## 1.0.0: the context index in 32, 16 or 8 bits

With long contexts each token picks 512 blocks of 4 tokens to attend to, by scoring an index key of every block (128 numbers a block and
layer). `index_bits` keeps those keys as fp32 (as before), fp16, or signed bytes with one fp32 scale a key. The queries, the sums and
everything the model reads through the picks are unchanged. **32 bits give the same bits as 0.11.0** (the load-time probe over logits, state, K/V rows and keys,
and the same texts). 16 bits (the default, `auto`) and 8 are lossy; what that did:

| | 32 bits | 16 bits | 8 bits |
| --- | ---: | ---: | ---: |
| blocks picked that 32 bits pick too (32K context) | 100% | 99.97% | 99.4% |
| the 64 best blocks kept | 100% | 100% | 100% |
| perplexity, code / documentation (32K context) | 1.4221 / 2.2971 | 1.4225 / 2.2990 | 1.4211 / 2.2990 |
| 40 look-alike facts in 248K tokens, asked one by one | 26 | 25 | 27 |

The 40 facts are lockers of people with nearly the same names, made to be confused; the wrong answers are mostly the same at every precision. With 8 bits, two
conversations of 956K tokens each, both full on one card, held six codes each at 2 to 97% of their depth: all 12 were found.
Speed is the same at every precision (up to 99K tokens, one conversation), except where 32 bits leave room only for small prompt steps:
three conversations of 256K read 750 tokens a second with 32 bits and 1,060 with 16.

## 0.10.0: several conversations, the same bits

With several slots on a card ([[Several conversations]]) conversations share steps, and **no result changes by a single bit**. A
prompt is read in the same parts as alone. Only windows of 2 to 8 tokens are put together, up to 16 tokens in one step: the kernels that take all columns
at once compute a column in the same way for 2 to 16 of them, and the kernels that take 8 at a time are called anew for each conversation. A
single token and a window of 9 to 16 run alone, as they do with one slot.

Compared byte for byte, alone and next to others: the logits of every window, the recurrent state at the end and the prompt's logits
(`engine/tests/test_slots.cu`); tokens and log-probabilities of chats, tool calls and constrained answers on a running server, in
every `prompt_order` and `balance` (`server/tests/test_slots.py`, `bench/slots_order.py`).

## 0.9.0: faster prompt reading, the same bits

0.9.0 reads prompts with new kernels, and **no result changes by a single bit**: there was nothing to gate, only to
compare. Each kernel does the same products in the same order as the one it replaces and differs in how the numbers get
to the arithmetic:

- **The prompt GEMMs** (`k_gemmC`, `NEO_GN_C`, `NEO_GN_CQ`, `NEO_GN_CE`). Measurements showed the earlier kernel,
  `k_gemmL`, held up by the number of instructions it issues and not by waiting for memory, and that many of those were
  neither products nor sums. The new one decodes weights with fewer instructions, loads them where the compiler does not
  have to wait for them, and gives every thread the same amount of work between barriers. What decides the bits is kept:
  the decoded fp16 weights and activations (both exact or rounded as before), one half2 partial sum per output with the
  even k in one half and the odd k in the other, its conversion to fp32 after the same number of products (every 32 k, or
  every 16 for the types with larger values), the same fused multiply-add into the fp32 sum in the same k order, the same
  rescale every 256 k and the same split of K.
- **The activations' fp16 form** is made once where two matrices read the same activations (`NEO_XH_REUSE`), and for the hc
  mixers in the norm that writes them (`NEO_HC_NORM_PREP`): the same scale, the same rounding, fewer passes.
- **Prompt attention** (`NEO_ATTN_C`): for each score the same 8 chains of 32 products, added as the same tree, the same
  softmax update every 256 keys and the same order of the sums over the values. Query values stay in registers, and each
  cache row is read in three 16-byte pieces instead of nine small loads.
- **The GDN's convolution and delta rule** (`NEO_GDN_CONV8`, `NEO_GDN_AHEAD`): inputs are asked for before they are needed.
  The sums are the same lines of code.

Checked:

| check, 0.8.0 against 0.9.0 | result |
| --- | --- |
| the prompt GEMMs on the model's real weights, 16 chunk lengths from 17 to 4,096 tokens | 2.5 billion outputs, none differ |
| prompt attention on random rows, with and without K/V streaming | none differ |
| prompt logits and greedy tokens, prompts of 3K and 20K tokens read in chunks of 100 to 4,096, K/V streaming on and off | 32 of 32 identical |
| the golden answers, K/V streaming on and off, and with every new switch at `0` | 28 of 28 identical |
| answers about images (four requests, six pictures) | identical |
| the arithmetic probe at load | the same hash, so 0.8.0's stored conversations are continued |

Each switch set to `0` runs 0.8.0's kernel, with the same results. Windows of up to 16 tokens, so all of writing and
drafting, use none of these kernels.

## 0.8.0: drafting windows of 9 to 16 tokens

Two changes make windows of 9 to 16 tokens (long n-gram drafts, mostly in code and edits) take the same kind of path as
windows of 1 to 8 already did:

- **`NEO_HC_TAIL_MAX`** (default `16`): the hc chain of such a window (post-norm, the next pre-norm and its mixers) runs in
  the persistent kernel that 1 to 8 tokens use, in fp32, instead of three launches. `8` is 0.7.0's limit.
- **`NEO_MVS_9`** (default `1`): a window of 9 takes its 9 columns in one pass of `k_ls_mvs` on the lane-sliced matrices
  (half2, as windows of 10 to 16 do), instead of 8 columns there and the 9th on the single-column fp32 kernel.

**`NEO_HC_TAIL_MAX=8 NEO_MVS_9=0` together restore 0.7.0's arithmetic bit for bit** (the 28 golden answers are
byte-identical to 0.7.0's with them). Windows of up to 8 tokens and single-token decode are not changed at all. Speed:
a step of 9 tokens (at depth 1K) takes 43.3 ms instead of 50.3, 12 tokens 52.6 instead of 58.9, 16 tokens 71.4 instead of
74.9; a code edit at temperature 1.0, which drafts windows of about 9 tokens, writes 183.8 tokens/s against 0.7.0's 171.7
(greedy: 201.8 against 192.1), with the same text as 0.7.0's settings. Tasks that rarely draft more than 8 tokens are
as fast as before.

It is a numeric change (the windows' sums are rounded differently), so it was taken only after gates.
Teacher-forced, with every window of the given size deferred as drafting does it, against one token at a time
(`engine/tests/path_kl.cu`); 0.7.0's settings, then 0.8.0's:

| text, window | perplexity | KL from one token at a time | |
| --- | ---: | ---: | --- |
| Vim `version9.txt`, 16 chunks of 512, windows of 9 | 5.1407 -> 5.1419 | 1.09e-2 -> 1.11e-2 | |
| the same, windows of 12 | 5.1652 -> 5.1467 | 1.11e-2 -> 1.23e-2 | top-1 96.45% -> 96.72%, 99th percentile 0.160 -> 0.128; **one token at KL 6.1** (0.7.0's largest: 0.79) |
| the same, windows of 13 | 5.1651 -> 5.1461 | | largest 0.86 |
| the same, windows of 14 | 5.1476 -> 5.1503 | | |
| the same, windows of 15 | 5.1570 -> 5.1408 | | |
| ggml-cuda source, 16 chunks of 512, windows of 12 | 2.7812 -> 2.7785 | 4.79e-3 -> 4.46e-3 | |
| the same, windows of 16 | 2.7776 -> 2.7804 | 4.56e-3 -> 5.09e-3 | |
| Vim `version9.txt`, the full text, windows of 12 / 16 | 3.3826 -> 3.3844 / 3.3816 -> 3.3849 | | one token at a time: 3.3832 |
| ggml-cuda source, the full text, windows of 12 / 16 | 2.1973 -> 2.2010 / 2.1997 -> 2.1985 | | one token at a time: 2.2020 |

The token at KL 6.1, in the windows of 12 on the Vim text, is deterministic (three runs gave the same) and the only one of
its size; 0.7.0's settings have none above 0.79 there. It was accepted as it is, together with the change. The
perplexities move both ways, by at most 0.019 on the 16 chunks and 0.004 on the full texts. Needles were found 3 of 3
times with both settings, and the code edit at temperature 1.0 wrote the same text as with 0.7.0's settings.

Because the change alters the K/V rows and recurrent state that such windows leave, conversations stored by 0.7.0 are
read again, not continued. From 0.8.0 on this no longer depends on a number raised by hand: the engine measures its own
arithmetic at load (see [[Long conversations]]).

## 0.7.0: 16-product partial sums (H16)

The verify windows of drafting (2 to 16 tokens) on the lane-sliced matrices (Q4_K, Q5_K, Q6_K and IQ4_XS) run in a new
kernel, `k_ls_mvs`: the activations are staged in shared memory and all of a window's columns, up to 16, are taken in one
pass, where the earlier kernels took them in parts of 8.

- **`NEO_LS_MVS`** (default `1`) is the kernel itself. It gives the same results as `0`, the earlier kernels in parts of
  8, bit for bit.
- **`NEO_MVS_H16`** (default `1`, with `NEO_LS_MVS`): each fp16 partial sum takes two 8-value groups, 16 products, before
  the fp32 conversion, instead of 8. The pair shares its scale (per 32 values for Q4_K, Q5_K and IQ4_XS; per 16 for
  Q6_K), and every partial stays below fp16's largest value (the worst case, IQ4_XS's extreme |q| = 127, gives 65024 <
  65504). **`NEO_MVS_H16=0` restores 8 partials: 0.6.2's arithmetic, bit for bit.**

H16 is a numeric change, so it was taken only after quality gates. Full-text perplexity, teacher-forced
(`engine/tests/path_kl.cu`):

| path | Vim's `version9.txt` | ggml-cuda source |
| --- | ---: | ---: |
| one token at a time | 3.3832 | 2.2020 |
| 4-token drafting windows, H16 (0.7.0's default) | 3.3797 | 2.1993 |
| 4-token drafting windows, 8 products (`NEO_MVS_H16=0`, 0.6.2) | 3.3825 | 2.2007 |

Needles 3/3, and answers at temperature 1 read clean. Single-token decode and prompt reading are not affected.

Because it changes the K/V rows and recurrent state a conversation stores, the engine's stored-state version went up with
it: conversations stored by 0.6.2 are read again, not continued (see [[Long conversations]]).

## The kernel changes before 0.7.0, and their gates

- **k_gemmN's gates** against the fp32 GEMM: perplexity (batch 512) 2.2013 / 3.3868 (fp32 2.2002 / 3.3872; ggml-cuda-12 /
  vim9); logits KL / top-1 agreement 9.3e-3 / 96.5% on a 113-token prompt and 1.7e-3 / 99.2% at ~8K tokens; needle
  retrieval 3/3 at 43.8K tokens; long answers read for coherence; self-correction markers ("wait", "hmm",
  "actually"...) 3.37 per 1K tokens against fp32's 4.53 and llama.cpp's 5.28 on the same 36 prompts
  (`bench/hesitation.py`).
- **Newer prompt GEMMs, first step.** Bit-identical prompt logits: k_gemmL, which loads each weight slice once
  (`NEO_GN_L=0` goes back to k_gemmN), 64-token dense tiles (`NEO_GN_D64=0`), and the lane-sliced IQ2 / IQ3_XXS experts
  (D2L, `NEO_D2L=0`; every value checked bit for bit at load). Expert tiles of at most 8 tokens run in k_gemmS
  (`NEO_ETINY=0` turns it off): the same fp16 partial sums as k_gemmN, the fp32 additions in another order. D2L's decode
  kernels are fp32 regroupings too. Perplexity before -> after: 512-token chunks 2.2005 / 3.3865 -> 2.2022 / 3.3864,
  window path (batch 8) 2.2012 / 3.3837 -> 2.2009 / 3.3856, 8192-token chunks 1.6908 / 2.7937 -> 1.6898 / 2.7928; needle
  3/3 at 43.8K.
- **Newer prompt GEMMs, second step** (128-token dense tiles, MTP catch-up, batch 2048). The fp16 quantities, the
  16-product partial sums and their grouping are unchanged.
  - Bit-identical: the tiles themselves (`NEO_GN_D128=0` turns them off) and the MTP catch-up that stores only K/V rows
    and index keys (`NEO_MTP_KV=0` runs the whole block).
  - fp32 additions in another order: matrices whose K is split over more blocks (`NEO_GN_KSD=0`, Q8_0 tiles
    `NEO_GN_Q128=0`) and the prompt's indexer scores (`NEO_IDX_T=0`).
  - The MTP input projection, used only to draft, takes the half2 GEMM for long prompts as well.
  - Prompts are read 2,048 tokens at a time (`NEO_BATCH=1024` for the earlier size).

  Perplexity before -> after: 512-token chunks 2.2022 / 3.3864 -> 2.2014 / 3.3893, window path 2.2009 / 3.3856 unchanged,
  8192-token chunks 1.6898 / 2.7928 -> 1.6921 / 2.7941. Logits KL / top-1 agreement 0 / 100% at 113 tokens, 2.2e-3 / 100%
  at ~8K. Needle 3/3 at 43.8K.
- **Decode attention in long contexts** (`NEO_ATTN_CELLS=0` restores the older split): a decode step reads about 2,050
  selected cells per layer, and its work is split by those cells instead of by position, which left most of the card
  idle in long contexts. fp32 throughout, the sums grouped differently; prompt reading and the first ~2K tokens are
  bit-identical. A one-token step at 39K / 78K / 94K tokens takes 12.6 / 13.3 / 13.5 ms instead of 15.1 / 18.6 / 19.8.
  Perplexity over 8192-token chunks on the window path, before -> after: 1.6904 / 2.7944 -> 1.6901 / 2.7948 (4-token
  windows), 1.6901 / 2.7921 -> 1.6916 / 2.7944 (16-token windows). Logits KL / top-1 agreement at 8K tokens: 1.1e-3 /
  100% (one token), 2.5e-3 / 99.2% (4), 1.4e-3 / 99.6% (16). Needle 3/3 at 43.8K and 4/4 at 94K.
- **Decode hc chain** (`NEO_HC_TAIL=0` goes back to three launches): for windows of up to 8 tokens the hc post-norm, the
  down_inject matvec and the up-mix run as one persistent kernel. fp32 throughout; bit-identical at one token; for 2-8
  tokens the down_inject sums use the one-token grouping per column (an fp32 regrouping). Window-path perplexity (batch 8)
  2.2003 / 3.3830 before, 2.2012 / 3.3837 after; prompt logits and greedy tokens identical.
- **Decode and verify-window GDN** (`NEO_GDN4=0` restores the older kernel): 4 threads per state column; the delta-rule
  sums over the 128 state rows are 4 partial sums of 32 added in order (an fp32 regrouping of the same products).
  Perplexity (batch 16, the window path) 2.2009 / 3.3852 before, 2.2021 / 3.3839 after; 200 greedy tokens identical after
  the 113-token prompt, 195 of 200 after the 8K prompt; needle 3/3 at 43.8K.
- **Prompt attention** (sparse, `NEO_ATTN_S`) and **prompt GDN** (`NEO_GDN2`) are fp32 regroupings of the same products
  (outputs within 2-6e-7 relative rms of the older kernels). Perplexity over 8192-token chunks: 1.6923 / 2.6819 before,
  1.6923 / 2.6802 after. Needle 3/3 at 43.8K.
- **Verify windows, half2** (`NEO_HALF2`), gates: perplexity 2.1980 / 3.3841 (ggml-cuda-12 / vim9) against fp32 2.2004 /
  3.3823 and llama.cpp 2.2022 ± 0.031 / 3.3880 ± 0.052; logits against fp32 on a 113-token prompt: top-1 98.2%, KL 1.0e-2
  (llama.cpp's own logits are at KL 3.0e-2 from fp32); long answers coherent.

## What has been verified

All figures below are the **0.5.0 release build** (0.5.1 uses the same engine, unchanged), unless a row says otherwise.
0.7.0's and 0.8.0's own gates are [above](#080-drafting-windows-of-9-to-16-tokens), and so are
[0.9.0's comparisons](#090-faster-prompt-reading-the-same-bits), which found no differing bit.

| check | result |
| --- | --- |
| dequantization vs ggml `to_float` | bit-exact, every value, 2 tensors per type |
| dot products vs fp64 | within fp32 rounding |
| tokenizer vs llama.cpp | identical on 162K tokens (two texts, a prompt, a chat render with special tokens) |
| perplexity, ggml-cuda text | Project Neo 2.2014, llama.cpp 2.2022 ± 0.031 |
| perplexity, Vim `version9.txt` | Project Neo 3.3893, llama.cpp 3.3880 ± 0.052 |
| perplexity, 8192-token chunks | Project Neo 1.6921 / 2.7941 (ggml-cuda / vim9) |
| needle retrieval | 3/3 at 43.8K tokens |
| K/V streaming vs all-on-card | bit-identical logits and texts, checked to 94K tokens and at 257K |
| loop guard `off` vs `nudge` with no detection | byte-identical, 36/36 answers |
| logprobs vs a CPU reference in double (0.7.0) | within 2.9e-6, also for drafted answers replayed window by window |
| constrained output (0.7.0) | 68 offline and 25 live checks, every answer valid against its schema |

How far the logits moved with each change of the kernels, and against which earlier kernel, is with that change
[above](#the-kernel-changes-before-070-and-their-gates).

## Drafting and exactness

Drafted tokens are accepted only when they match the model's own choice, so the output is a sample of the model itself.
But draft windows add up their floating-point sums in a different order from single-token decoding, partly in half
precision, so **greedy text often differs in places** from a run without drafting, where two tokens are nearly tied. Of 28
test answers, 0.10.1's differ in 23 from its own answers with drafting off. Draft lengths also depend on costs timed at
load, so two server starts can differ too; `NEO_CALIBRATE=0` fixes the costs and makes drafting repeatable for A/B tests
of outputs.

0.10.2 chooses its windows differently (a lookup only from 10 matching tokens; an MTP draft only while its chance of being
accepted pays for it), so other tokens are checked together, and 24 of the same 28 answers differ somewhere from 0.10.1's.
With 0.10.1's windows (`NEO_DRAFT_ODDS=0 NEO_DRAFT_MATCH=3`, with `NEO_CALIBRATE=0`) all 28 are the same, and with drafting
off both versions give the same 28. Both get all 30 known-answer tasks right. The window's length never depends on a
random draw, so sampling keeps the model's distribution: 1,800 sampled answers of each version are alike as a whole.
The faster sampler of 0.10.2 draws the same tokens as before, to the last bit.

## What is not claimed

- The engine does not reproduce llama.cpp's logits exactly; some sums are partly in half precision
  ([Precision](#precision)). How close it is, is what the perplexity figures above measure.
- Speed benchmarks run with the loop guard off, so the numbers in [[Performance]] are the plain engine's.
