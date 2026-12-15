# Numerics

Project Neo is checked against llama.cpp rather than trusted. This page says what precision is used where, and what has
been verified.

## Precision

- **Weights are used exactly as stored.** Dequantization matches llama.cpp bit for bit for all 13 types in the file.
- **K/V cache**: int8 (`q8_0` blocks, Hadamard-rotated like llama.cpp's `q8_0` cache).
- **Single-token decode, decode experts, attention and the GDN state**: fp32 activations and fp32 accumulation.
- **Prompt reading** (windows of 17+ tokens), quantized matrices including experts: half2 by default, chosen after quality
  gates; `SOLO_GEMM_H2=0` restores the fp32 GEMM. BF16/F32 matrices stay fp32. What is fp16:
  - the weights as `d*q - m` with `q` an exact fp16 integer (`|q| <= 128`; every value of every matrix is checked at load);
  - the activations, scaled per (row, 256-value block) by a power of two into [8, 16);
  - partial sums of products, flushed to fp32 (the bound keeps every partial below 32768).

  Scales, K-quant mins (fp32 activation sums), the per-256 rescale, split-K and the outputs stay fp32. The basic
  kernel, k_gemmN, groups the fp16 partials by k pairs: a half2 accumulator holds one output, its low half the even k,
  its high half the odd k, each half at most 16 products (flushed every 32 k; every 16 k for Q6_K, IQ2_XS, IQ2_S,
  IQ1_M), then `acc += (d 2^-s) (lo + hi)` in fp32. The newer kernels below keep these partial sums.
- **Verify windows of 2-16 tokens** (drafting), dense matrices (Q8_0, Q4_K, Q5_K, Q6_K, IQ4_XS): half2 by default, chosen
  after quality gates; `SOLO_HALF2=0` restores fp32. What is fp16:
  - the activations, scaled per (column, 256-value block) by a power of two so the block's largest |x| is in [32, 64);
  - per lane, fp16 partial sums of products for every 8-weight group (bounded below 32768). Since 0.7.0 the lane-sliced
    matrices add two 8-value groups into one fp16 partial, 16 products, before the fp32 conversion
    ([below](#070-16-product-partial-sums-h16)).

  The weights decode exactly to fp16 integers. Block scales, Q4_K/Q5_K mins (with fp32 activation sums), the sums across
  lanes and the row sums stay fp32.

## 0.7.0: 16-product partial sums (H16)

The verify windows of drafting (2 to 16 tokens) on the lane-sliced matrices (Q4_K, Q5_K, Q6_K and IQ4_XS) run in a new
kernel, `k_ls_mvs`: the activations are staged in shared memory and all of a window's columns, up to 16, are taken in one
pass, where the earlier kernels took them in parts of 8.

- **`SOLO_LS_MVS`** (default `1`) is the kernel itself. It gives the same results as `0`, the earlier kernels in parts of
  8, bit for bit.
- **`SOLO_MVS_H16`** (default `1`, with `SOLO_LS_MVS`): each fp16 partial sum takes two 8-value groups, 16 products, before
  the fp32 conversion, instead of 8. The pair shares its scale (per 32 values for Q4_K, Q5_K and IQ4_XS; per 16 for
  Q6_K), and every partial stays below fp16's largest value (the worst case, IQ4_XS's extreme |q| = 127, gives 65024 <
  65504). **`SOLO_MVS_H16=0` restores 8 partials: 0.6.2's arithmetic, bit for bit.**

H16 is a numeric change, so it was taken only after quality gates. Full-text perplexity, teacher-forced
(`engine/tests/path_kl.cu`):

| path | Vim's `version9.txt` | ggml-cuda source |
| --- | ---: | ---: |
| one token at a time | 3.3832 | 2.2020 |
| 4-token drafting windows, H16 (0.7.0's default) | 3.3797 | 2.1993 |
| 4-token drafting windows, 8 products (`SOLO_MVS_H16=0`, 0.6.2) | 3.3825 | 2.2007 |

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
  (`SOLO_GN_L=0` goes back to k_gemmN), 64-token dense tiles (`SOLO_GN_D64=0`), and the lane-sliced IQ2 / IQ3_XXS experts
  (D2L, `SOLO_D2L=0`; every value checked bit for bit at load). Expert tiles of at most 8 tokens run in k_gemmS
  (`SOLO_ETINY=0` turns it off): the same fp16 partial sums as k_gemmN, the fp32 additions in another order. D2L's decode
  kernels are fp32 regroupings too. Perplexity before -> after: 512-token chunks 2.2005 / 3.3865 -> 2.2022 / 3.3864,
  window path (batch 8) 2.2012 / 3.3837 -> 2.2009 / 3.3856, 8192-token chunks 1.6908 / 2.7937 -> 1.6898 / 2.7928; needle
  3/3 at 43.8K.
- **Newer prompt GEMMs, second step** (128-token dense tiles, MTP catch-up, batch 2048). The fp16 quantities, the
  16-product partial sums and their grouping are unchanged.
  - Bit-identical: the tiles themselves (`SOLO_GN_D128=0` turns them off) and the MTP catch-up that stores only K/V rows
    and index keys (`SOLO_MTP_KV=0` runs the whole block).
  - fp32 additions in another order: matrices whose K is split over more blocks (`SOLO_GN_KSD=0`, Q8_0 tiles
    `SOLO_GN_Q128=0`) and the prompt's indexer scores (`SOLO_IDX_T=0`).
  - The MTP input projection, used only to draft, takes the half2 GEMM for long prompts as well.
  - Prompts are read 2,048 tokens at a time (`SOLO_BATCH=1024` for the earlier size).

  Perplexity before -> after: 512-token chunks 2.2022 / 3.3864 -> 2.2014 / 3.3893, window path 2.2009 / 3.3856 unchanged,
  8192-token chunks 1.6898 / 2.7928 -> 1.6921 / 2.7941. Logits KL / top-1 agreement 0 / 100% at 113 tokens, 2.2e-3 / 100%
  at ~8K. Needle 3/3 at 43.8K.
- **Decode attention in long contexts** (`SOLO_ATTN_CELLS=0` restores the older split): a decode step reads about 2,050
  selected cells per layer, and its work is split by those cells instead of by position, which left most of the card
  idle in long contexts. fp32 throughout, the sums grouped differently; prompt reading and the first ~2K tokens are
  bit-identical. A one-token step at 39K / 78K / 94K tokens takes 12.6 / 13.3 / 13.5 ms instead of 15.1 / 18.6 / 19.8.
  Perplexity over 8192-token chunks on the window path, before -> after: 1.6904 / 2.7944 -> 1.6901 / 2.7948 (4-token
  windows), 1.6901 / 2.7921 -> 1.6916 / 2.7944 (16-token windows). Logits KL / top-1 agreement at 8K tokens: 1.1e-3 /
  100% (one token), 2.5e-3 / 99.2% (4), 1.4e-3 / 99.6% (16). Needle 3/3 at 43.8K and 4/4 at 94K.
- **Decode hc chain** (`SOLO_HC_TAIL=0` goes back to three launches): for windows of up to 8 tokens the hc post-norm, the
  down_inject matvec and the up-mix run as one persistent kernel. fp32 throughout; bit-identical at one token; for 2-8
  tokens the down_inject sums use the one-token grouping per column (an fp32 regrouping). Window-path perplexity (batch 8)
  2.2003 / 3.3830 before, 2.2012 / 3.3837 after; prompt logits and greedy tokens identical.
- **Decode and verify-window GDN** (`SOLO_GDN4=0` restores the older kernel): 4 threads per state column; the delta-rule
  sums over the 128 state rows are 4 partial sums of 32 added in order (an fp32 regrouping of the same products).
  Perplexity (batch 16, the window path) 2.2009 / 3.3852 before, 2.2021 / 3.3839 after; 200 greedy tokens identical after
  the 113-token prompt, 195 of 200 after the 8K prompt; needle 3/3 at 43.8K.
- **Prompt attention** (sparse, `SOLO_ATTN_S`) and **prompt GDN** (`SOLO_GDN2`) are fp32 regroupings of the same products
  (outputs within 2-6e-7 relative rms of the older kernels). Perplexity over 8192-token chunks: 1.6923 / 2.6819 before,
  1.6923 / 2.6802 after. Needle 3/3 at 43.8K.
- **Verify windows, half2** (`SOLO_HALF2`), gates: perplexity 2.1980 / 3.3841 (ggml-cuda-12 / vim9) against fp32 2.2004 /
  3.3823 and llama.cpp 2.2022 ± 0.031 / 3.3880 ± 0.052; logits against fp32 on a 113-token prompt: top-1 98.2%, KL 1.0e-2
  (llama.cpp's own logits are at KL 3.0e-2 from fp32); long answers coherent.

## What has been verified

All figures below are the **0.5.0 release build** (0.5.1 uses the same engine, unchanged), unless a row says otherwise.
0.7.0's own gates are [above](#070-16-product-partial-sums-h16).

| check | result |
| --- | --- |
| dequantization vs ggml `to_float` | bit-exact, every value, 2 tensors per type |
| dot products vs fp64 | within fp32 rounding |
| tokenizer vs llama.cpp | identical on 162K tokens (two texts, a prompt, a chat render with special tokens) |
| perplexity, ggml-cuda text | Project Neo 2.2014, llama.cpp 2.2022 ± 0.031 |
| perplexity, Vim `version9.txt` | Project Neo 3.3893, llama.cpp 3.3880 ± 0.052 |
| perplexity, 8192-token chunks | Project Neo 1.6921 / 2.7941 (ggml-cuda / vim9) |
| logits vs llama.cpp, 113-token prompt | KL 0 / top-1 100% |
| logits vs llama.cpp, ~8K tokens | KL 2.2e-3 / top-1 100% |
| needle retrieval | 3/3 at 43.8K tokens |
| K/V streaming vs all-on-card | bit-identical logits and texts, checked to 94K tokens and at 257K |
| loop guard `off` vs `nudge` with no detection | byte-identical, 36/36 answers |
| logprobs vs a CPU reference in double (0.7.0) | within 2.9e-6, also for drafted answers replayed window by window |
| constrained output (0.7.0) | 68 offline and 25 live checks, every answer valid against its schema |

Earlier builds' figures, for reference: the first half2 GEMM (k_gemmN) measured KL 9.3e-3 / top-1 96.5% at 113 tokens and
1.7e-3 / 99.2% at ~8K, with perplexity 2.2013 / 3.3868. The later kernels improved on that to the 0.5.0 figures above.

## Drafting and exactness

Drafted tokens are accepted only when they match the model's own choice, so the output is a sample of the model itself.
But draft windows add up their floating-point sums in a different order from single-token decoding, partly in half
precision, so **greedy text can occasionally differ** from a run without drafting. Draft lengths also depend on costs
timed at load, so two server starts can differ too; `SOLO_CALIBRATE=0` fixes the costs and makes drafting repeatable for
A/B tests of outputs.

## What is not claimed

- The engine does not reproduce llama.cpp's logits exactly; it matches within fp32 rounding, which is what the perplexity
  and top-1 figures above measure.
- Speed benchmarks run with the loop guard off, so the numbers in [[Performance]] are the plain engine's.
