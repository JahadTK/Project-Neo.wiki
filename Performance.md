# Performance

**To measure your own computer:** `./neo bench`, with the server running and nothing else to do. It takes about four minutes and
prints a table to share. Texts and answer lengths are fixed, so results of the same bench version can be compared: writing (greedy, no
reasoning; code, an explanation and a story), reading 4K, 16K and 48K tokens, and several conversations at once, each compared with
the *same* task alone. The numbers below come from other, longer tests and are not the same measure.

All numbers are from Tesla P100-PCIE-16GB cards at stock clocks (1328 MHz, 175 W limit), tokens per second, unless stated
otherwise.

## 1.2.0

Every model on one card and on two that work as one ([[Models]]), measured with `bench/matrix.py`, 26 December 2026; the result files are in `bench/results-1.2.0`. Rows marked ¹ were measured with 1.0.0 (24 December, `bench/results-1.0.0`) and not again.

### One conversation

`bench.py` of Scream-P100, greedy, 64K context:

| one conversation | fresh text | code / doc edits | reading 39K tokens | writing after it |
| --- | ---: | ---: | ---: | ---: |
| Q4_K_XL, two cards | 170.6 | 364 / 392 | 2,434 | 137.0 |
| IQ3_XXS, two cards | 174.5 | 351 / 382 | 2,341 | 137.7 |
| IQ2_S, two cards | 176.1 | 344 / 365 | 2,358 | 144.4 |
| IQ3_XXS, one card | 130.6 | 253 / 275 | 1,133 | 104.7 |
| IQ2_S, one card | 131.0 | 244 / 265 | 1,147 | 108.7 |
| Q4_K_XL, one card | 77.2 | 121 / 128 | 581 | 66.7 |

![Every model on one card and on two that work as one](https://raw.githubusercontent.com/JahadTK/Project-Neo/main/docs/images/neo-models.png)

Swift is as fast as IQ3_XXS. Q4_K_XL gains the most from two cards, because one card cannot hold it and has to fetch a part of its experts from system memory. The smaller files
read twice as fast on two cards, edit 1.4 times and write fresh text 1.3 times as fast: a token that is written needs 80 exchanges between the cards, whatever the file. On two cards all four are
about equally fast, because the experts, the only large difference between the files, are then a small part of the time.

### Long conversations

One conversation in a 1M context that grows step by step: reading the next part / writing 300 tokens there. The speed of a step is that of its new tokens, one run:

| tokens in the conversation | 32K | 128K | 256K | 512K | 900K |
| --- | ---: | ---: | ---: | ---: | ---: |
| Q4_K_XL, two cards | 2,314 / 152 | 2,157 / 142 | 1,828 / 129 | 1,495 / 116 | 1,114 / 81 |
| IQ3_XXS, two cards | 2,272 / 161 | 2,182 / 148 | 2,004 / 137 | 1,787 / 122 | 1,495 / 103 |
| IQ2_S, two cards ¹ | 2,215 / 146 | 2,133 / 127 | 1,944 / 123 | 1,730 / 102 | 1,472 / 81 |
| IQ3_XXS, one card | 1,149 / 124 | 1,101 / 109 | 1,004 / 104 | 873 / 92 | 715 / 80 |
| IQ2_S, one card ¹ | 1,111 / 107 | 1,071 / 94 | 993 / 90 | 872 / 79 | 720 / 67 |
| Q4_K_XL, one card ¹ | 566 / 64 | 558 / 60 | 534 / 60 | 495 / 56 | 441 / 49 |

![One conversation, up to 900K tokens](https://raw.githubusercontent.com/JahadTK/Project-Neo/main/docs/images/wiki/neo-context.png)

### Several conversations at once

All together, 128K context each, with short prompts / at 13K to 17K tokens of context. Each writes another text, two of them code and two prose:

| conversations writing at once | 1 | 2 | 3 | 4 |
| --- | ---: | ---: | ---: | ---: |
| Q4_K_XL, two cards | 201 / 187 | 218 / 196 | 241 / 214 | 239 / 214 |
| IQ3_XXS, two cards | 202 / 190 | 217 / 204 | 242 / 226 | 244 / 225 |
| IQ2_S, two cards ¹ | 182 / 169 | 200 / 181 | 231 / 206 | 234 / 208 |
| IQ3_XXS, one card | 166 / 144 | 172 / 152 | 188 / 166 | 190 / 166 |
| IQ2_S, one card ¹ | 141 / 125 | 148 / 133 | 160 / 142 | 159 / 141 |
| Q4_K_XL, one card ¹ | 81 / 76 | 77 / 73 | 79 / 75 | 77 / 75 |

Several long conversations at once, each with the longest context there is for so many (1.0.0):

| several long conversations writing | two: longest context each | index bits | together at 200K tokens each | four: longest context each | index bits | together at 100K tokens each |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Q4_K_XL, two cards | 1M | 16 | 139 | 1M | 8 | 170 |
| IQ3_XXS, two cards | 1M | 8 | 144 | 669K | 8 | 171 |
| IQ2_S, two cards | 1M | 16 | 143 | 1M | 16 | 177 |
| IQ3_XXS, one card | 1M | 8 | 109 | 669K | 8 | 126 |
| IQ2_S, one card | 1M | 16 | 113 | 1M | 16 | 127 |
| Q4_K_XL, one card | 1M | 8 | 65 | 470K | 8 | 66 |

### Reading and writing at the same time

A prompt of 50K tokens is read while another conversation writes at 14K tokens of context, for each `balance`: read + written.

| reading + writing, tokens per second | `writing` | `balanced` | `reading` |
| --- | ---: | ---: | ---: |
| Q4_K_XL, two cards | 902 + 126 | 1,404 + 75 | 1,876 + 33 |
| IQ3_XXS, two cards | 905 + 121 | 1,399 + 75 | 1,861 + 31 |
| IQ2_S, two cards ¹ | 877 + 112 | 1,347 + 69 | 1,806 + 30 |
| IQ3_XXS, one card | 459 + 95 | 718 + 58 | 941 + 24 |
| IQ2_S, one card ¹ | 455 + 80 | 705 + 49 | 922 + 21 |
| Q4_K_XL, one card ¹ | 232 + 45 | 359 + 26 | 475 + 9 |

With four at once, all together:

| prompts read + answers written | `writing` | `balanced` | `reading` |
| --- | ---: | ---: | ---: |
| Q4_K_XL, two cards: 1 + 3 | 890 + 129 | 1,382 + 81 | 1,833 + 35 |
| Q4_K_XL, two cards: 2 + 2 | 909 + 106 | 1,383 + 70 | 1,820 + 32 |
| Q4_K_XL, two cards: 3 + 1 | 896 + 120 | 1,396 + 72 | 1,847 + 31 |
| IQ3_XXS, one card: 1 + 3 | 467 + 103 | 712 + 63 | 936 + 27 |
| IQ3_XXS, one card: 2 + 2 | 463 + 88 | 712 + 57 | 938 + 25 |
| IQ3_XXS, one card: 3 + 1 | 459 + 94 | 716 + 58 | 950 + 25 |

Several prompts with nobody writing are read as fast together as one alone. More: [[Several conversations]].

### 1.0.0 against 0.11.1, one card

Three runs each, alternating, a fresh server per run:

| one card, IQ3_XXS | 0.11.1 | 1.0.0 | change |
| --- | ---: | ---: | ---: |
| fresh text (`bench.py`), greedy | 115.6 | 115.8 | +0.2% |
| fresh text at the model's sampling | 103.7 | 105.7 | +1.9% |
| code edit | 193.9 | 196.5 | +1.4% |
| document edit | 205 | 207 | +1.3% |
| reading 39K tokens | 1,092 | 1,099 | +0.6% |
| reading 60K tokens | 1,084 | 1,092 | +0.8% |
| writing after the 39K tokens | 93.2 | 92.6 | -0.6% |

Nothing was given up for the new models: with the default file on one card the same kernels run.

### Accuracy of the files

Perplexity on the same tokens, in chunks of 512 and in one chunk of 32,768, the second half of each scored:

| perplexity, lower is better | code, 512 | documentation, 512 | code, 32K | documentation, 32K |
| --- | ---: | ---: | ---: | ---: |
| Q4_K_XL | 2.1858 | 3.3445 | 1.4154 | 2.2872 |
| IQ3_XXS | 2.2014 | 3.3893 | 1.4210 | 2.2982 |
| IQ2_S | 2.1933 | 3.4951 | 1.4390 | 2.3291 |
| Swift IQ3_XXS (a fine-tune) | 2.1832 | 3.3216 | 1.4193 | 2.2958 |

Q4_K_XL is the closest to the original of the three builds of it. IQ2_S costs most on documentation. Swift is another model, so its figures say how well it knows these texts, not how
much its file lost.

## Older versions

**0.10.2** writes faster: a faster sampler and better drafting. **0.10.0** and **0.10.1** changed nothing in how one
conversation at a time is computed; what was new there is several at once on one card.

## 0.10.2 against 0.10.1, one card

Three runs each, 0.10.1 and 0.10.2 alternating, a fresh server per run, on prompts not used to tune the drafting
(`bench/draft_kinds.py`: prose, chat, code, JSON, reasoning, edits and other languages). "The model's sampling" is
temperature 1.0, top-p 0.95, top-k 20: the model's own recommendation and Neo's default. Tokens per second:

| test | 0.10.1 | 0.10.2 | change |
| --- | ---: | ---: | ---: |
| mixed texts, the model's sampling, reasoning off | 97.9 | 115.5 | +18% |
| the same with reasoning on (default effort) | 89.9 | 105.6 | +17% |
| mixed texts, temperature 0.7 / top-p 0.80 (one run) | 100.2 | 116.1 | +16% |
| mixed texts, greedy | 116.9 | 123.4 | +5.6% |
| fresh text (`bench.py`), greedy | 108.8 | 115.2 | +5.7% |
| drafting tasks, at the start of the context / at ~15K tokens, greedy | 119.4 / 104.6 | 125.1 / 108.8 | +4.6 / +4.0% |
| a code edit at temperature 1.0 / greedy | 183.3 / 201.6 | 189.7 / 198.5 | +3.5 / -1.5% |
| two / four conversations on one card (`slots`), all together | 113.9 / 122.9 | 124.3 / 134.1 | +9% |

By kind of text, at the model's sampling: prose 79 to 93, chat 87 to 106, other languages 78 to 95, code 109 to 129, JSON 98
to 120, reasoning 112 to 127, edits 167 to 178.

Where it comes from, about half each:

- **The sampler.** With top-k or top-p, picking a token looked for its cut over the whole 248K-token row many times in each
  step, about 3 ms of a 15 to 20 ms step. It now looks over a short list of the tokens near the top and finds the same cut:
  the tokens drawn are the same, to the last bit. Greedy answers do not use it.
- **Drafting.** A guess from earlier text of the same conversation is used only from 10 matching tokens on: on shorter matches
  it was right half as often as the model's MTP drafts at the same places. Each MTP draft goes into the window only while
  its chance of being accepted pays for the extra column. Of the drafted tokens, 81% are now accepted, against 71%.

Greedy and seeded answers can differ from 0.10.1's in places: see [[Numerics]]. Both versions got all 30 known-answer tasks of
`bench/known_answers.json` right. `NEO_DRAFT_ODDS=0 NEO_DRAFT_MATCH=3` gives 0.10.1's drafting back.

## 0.9.0 against 0.8.0, one card

Four runs each, 0.8.0 and 0.9.0 alternating on one card, a fresh server per run, prompt reading measured first and the
clocks logged:

| test | 0.8.0 | 0.9.0 | change |
| --- | ---: | ---: | ---: |
| prompt reading, 4K / 15K / 64K tokens | 897 / 896 / 894 | 1033 / 1046 / 1052 | +15 / +17 / +18% |
| decode, fresh text (`bench.py`) | 109.2 | 109.2 | unchanged |
| decode after a 16.9K-token prompt | 110.0 | 109.8 | within noise |
| drafting tasks, at the start of the context / at ~15K tokens | 119.6 / 104.9 | 119.7 / 104.8 | within noise |
| a code edit at temperature 1.0 (long drafts) / greedy | 182.6 / 200.9 | 182.9 / 201.1 | within noise |

While it reads, 0.9.0 keeps the card busier, and at the 175 W limit the card answers with a lower clock: about 1,254 MHz
on average against 1,280 for 0.8.0, both at 77 to 78 °C. The figures above are with that included.

Decode after a 60K-token prompt, 512 tokens, ten runs each: 134.4 and 134.3 tokens/s, with the same text.

Where it comes from: new kernels for the prompt's matrix products, its attention and its recurrent layers, with the same
bits as before: [[Numerics]]. Writing uses none of them.

**Smaller chunks.** Prompts are read 2,048 tokens at a time, or fewer with the `batch` setting or a very large context;
4,096 only with `NEO_BATCH`. On a hotter card (80 °C), a 15K-token prompt, two runs each:

| tokens per chunk | 0.8.0 | 0.9.0 | change |
| ---: | ---: | ---: | ---: |
| 512 | 693 | 761 | +10% |
| 1,024 | 858 | 986 | +15% |
| 2,048 (the default) | 895 | 1048 | +17% |
| 4,096 | 934 | 1109 | +19% |

## 0.8.0 against 0.7.0, one card

Four runs each, 0.7.0 and 0.8.0 alternating on one card, a fresh server per run, prompt reading measured first and the
clocks logged (about 1,290 MHz for both):

| test | 0.7.0 | 0.8.0 | change |
| --- | ---: | ---: | ---: |
| a code edit at temperature 1.0 (607 tokens, long n-gram drafts) | 171.7 | 183.8 | +7.1% |
| the same edit, greedy | 192.1 | 201.8 | +5.1% |
| decode, fresh text (`bench.py`) | 108.6 | 109.5 | +0.8%, within noise |
| decode after a 16.9K-token prompt | 109.4 | 110.4 | +0.9%, within noise |
| drafting tasks, at the start of the context | 119.2 | 120.3 | +0.9%, within noise |
| drafting tasks, at ~15K tokens | 104.9 | 104.3 | -0.5%, within noise |
| prompt reading, 4K / 15K / 64K tokens | 888 / 891 / 891 | 896 / 893 / 893 | within noise |

Prompt reading: the means of runs 2 to 4 of each; 0.7.0's first run, on a card still cold and at a higher clock (1,309
MHz against about 1,280), read at 911 / 918 / 912.

Where it comes from: drafting windows of 9 to 16 tokens run their hc chain in the persistent fp32 kernel that shorter
windows use, and a window of 9 takes its columns in one pass (`NEO_HC_TAIL_MAX`, `NEO_MVS_9`). A step of 9 tokens takes
43.3 ms instead of 50.3, 12 tokens 52.6 instead of 58.9, 16 tokens 71.4 instead of 74.9 (depth 1K). Windows that long are
drafted mostly where the answer repeats what the conversation holds, as in code edits; other text rarely drafts past 8 and
writes at 0.7.0's speed. The gates, and the switches for 0.7.0's arithmetic: [[Numerics]].

## 0.7.0 against 0.6.2, one card

Three runs each:

| test | 0.6.2 | 0.7.0 | change |
| --- | ---: | ---: | ---: |
| decode, fresh text (`bench.py`) | 101.0 | 108.9 | +7.9% |
| decode after a 16.9K-token prompt | 102.6 | 110.1 | +7.3% |
| drafting tasks, at the start of the context | 110.1 | 120.3 | +9.3% |
| drafting tasks, at ~15K tokens | 97.5 | 104.2 | +6.9% |
| prompt reading, 4K / 15K / 64K tokens | 886 / 897 / 895 | 881 / 891 / 892 | unchanged (within noise) |

Where it comes from: the verify windows of drafting (2 to 16 tokens) run on the lane-sliced matrices in a new kernel,
`k_ls_mvs`, that stages the activations in shared memory and takes all of a window's columns in one pass, with fp16
partial sums of 16 products (H16) instead of 8. Single-token decode and prompt reading are not changed. The quality
gates, and `NEO_MVS_H16=0` for 0.6.2's arithmetic: [[Numerics]].

## Several cards

N identical conversations (or prompts) at once, one per card, 64K context, a copy of IQ3_XXS on each (`bench/cards.py`), 1.2.0; rows marked ¹ are 1.0.0's, two runs each.
Each cell is the rate of each conversation or prompt / the sum of the rates:

|  | 1 card | 2 cards | 3 cards |
| --- | ---: | ---: | ---: |
| writing, fresh text, 300 tokens, greedy | 129.5 / 129.3 | 129.7 / 258.5 | 129.5 / 385.9 (2.98x) |
| at the model's sampling (1.0 / 0.95 / 20) ¹ | 105.5 / 105.4 | 104.6 / 208.2 | 105.5 / 315.4 (2.99x) |
| writing a long answer, 2,048 tokens, greedy ¹ | 104.5 / 104.5 | 101.8 / 203.4 | 104.3 / 312.7 |
| reading a fresh 60K-token prompt | 1125 / 1125 | 1137 / 2274 | 1133 / 3399 (3.02x) |

0.10.2's: fresh text 113.9 / 113.8, 113.9 / 227.5 and 114.4 / 341.9 on 1, 2 and 3 cards; at the model's sampling 101.9 / 101.8, 102.5 / 204.4 and 102.6 / 306.8.

0.10.1's, in the same runs: fresh text 107.5 / 107.4, 108.0 / 215.7 and 107.9 / 323.1 on 1, 2 and 3 cards; at the model's
sampling 86.7 / 86.5, 87.7 / 175.2 and 87.3 / 261.7; long answers 98.5 / 98.5, 98.0 / 196.0 and 98.9 / 296.6.

0.9.0's: fresh text 108.4 / 108.2, 108.6 / 216.9 and 108.6 / 325.0; long answers 99.0 / 99.0, 98.6 / 197.2 and 99.0 / 297.0.

0.8.0's, in the same runs: fresh text 108.0 / 107.9, 108.6 / 217.1 and 108.1 / 323.7 on 1, 2 and 3 cards; long answers 98.3 / 98.3, 98.9 / 197.8
and 97.9 / 293.7.

0.7.0's, the same way: fresh text 108.5 / 108.3, 108.6 / 216.7 and 108.5 / 324.4; long answers 98.7 / 98.7, 98.6 / 197.2 and
99.3 / 298.0.

Prompt reading, 0.8.0's: 896 / 896, 899 / 1799 and 889 / 2668. Three runs each, two prompts a run; every card reads the same
fresh text at the same moment. The second card of the test machine runs hottest (80 °C) and so at a lower clock than the others.

Long answers gained less from 0.7.0 (4 to 5.5%) than fresh text (7 to 8%).

- **decode rate** is what one answer is written at: the tokens it generated divided by the time spent generating them,
  measured per request by the server. Prompt reading is not in it. It is the same on one card and on three, because a
  request never spans cards.
- **sum of the decode rates** is what all the cards write together: every token generated inside the common decode
  window, divided by the window's length. The window runs from the moment the last conversation produced its first token
  to the moment the first one produced its last, so all of them are decoding and none is reading its prompt.
- **prompt reading** is a separate rate (prompt tokens over the time spent reading them) and is in neither of the writing
  rows. Its sum is the tokens all cards read inside the common reading window (from the last card's start to the first
  one's end) over that window's length.

![Writing and prompt reading on one, two and three cards: the rate of each conversation or prompt, and the sum](https://raw.githubusercontent.com/JahadTK/Project-Neo/main/docs/images/neo-unity-scaling.png)

See [[Several cards]].

### Earlier several-card figures

The figures this wiki and the README gave from 0.5.1 to 0.6.2, with the engine before 0.7.0 and the same method, the mean
of two clean runs:

| cards | conversations at once | decode rate of each | sum of the decode rates |
| --- | ---: | ---: | ---: |
| fresh text, 300-token answers | | | |
| 1 | 1 | 100.9 tokens/s | 100.7 tokens/s |
| 2 | 2 | 101.1 tokens/s | 201.5 tokens/s (2.00x) |
| 3 | 3 | 101.8 tokens/s | 304.3 tokens/s (3.02x) |
| a long answer, 2,048 tokens | | | |
| 1 | 1 | 94.3 tokens/s | 94.3 tokens/s |
| 2 | 2 | 94.7 tokens/s | 189.3 tokens/s (2.01x) |
| 3 | 3 | 94.5 tokens/s | 283.4 tokens/s (3.01x) |

The third card sits on PCIe x8 and was as fast as the two on x16 (100.7 tokens/s fresh, 94.6 long, alone). Greedy answers
that were the same on every card in the long case occasionally differed by a few words between cards in the fresh case,
through drafting (see [[Numerics]]); the token counts were the same.

If you measure end to end instead (all tokens over the wall time, prompt reading included), three cards gave 271
tokens/s on that fresh test: lower, because each round also waits for the prompts to be read.

> **Correction (0.5.1).** 0.5.0 gave 275 tokens/s for three cards. That figure was tokens over wall time with prompt
> reading counted in, not the decode rates summed. Measured properly, the decode rates of three cards summed to 304
> tokens/s on the fresh test (283 on a long answer). End to end, prompt reading included, the same fresh test gave 271.

## Handover

| conversation | moved between cards | read again |
| --- | ---: | ---: |
| 44,000 tokens | 7 ms | none |
| 228,000 tokens | 34 ms | none |

The move itself, from `/stats`, with a 768K context on two cards (1.0.0, `bench/handover.py`). ms: milliseconds, thousandths of a second.

## Against llama.cpp

![Project Neo against llama.cpp on the same card](https://raw.githubusercontent.com/JahadTK/Project-Neo/main/docs/images/neo-unity-speed.png)

| test, tokens per second | Project Neo 1.2.0, 64K context | llama.cpp d264076 | ratio |
| --- | ---: | ---: | ---: |
| writing, fresh text | 130.6 | 44.4 | 2.9x |
| code edits (a .py file repeated with a change) | 253.5 | 57.7 | 4.4x |
| doc edits (a .md file repeated with a change) | 275.5 | 62.0 | 4.4x |
| reading a 38.8K-token prompt | 1,133 | 395 | 2.9x |
| writing after the long read | 104.7 | 33.1 | 3.2x |
| reading a 2K / 8K-token prompt | 1,004 / 1,118 | 522 / 506 | 1.9x / 2.2x |

Project Neo: 26 December 2026, the median of four runs. llama.cpp was measured on 8 December and not again: a newer version may be faster.

llama.cpp is upstream commit d264076 on the same card with the same model file, built for `sm_60` with CUDA 12.6, with its
MTP drafting on (`bench/llama_ref.sh`). Project Neo drafts with the model's MTP block and with n-gram lookup.

> Drafted tokens are accepted only when they match the model's own choice, but draft windows add up their floating-point
> sums in a different order from single-token decoding, partly in half precision, so greedy text often differs in places
> from a run without drafting, at near ties (see [[Numerics]]).

## Two cards, the same model file

![The same model file on two Tesla P100s](https://raw.githubusercontent.com/JahadTK/Project-Neo/main/docs/images/neo-vs-2card.png)

Since 1.0.0 Neo runs the file the 2-card engines run, Unsloth's UD-Q4_K_XL, split over two P100s as they do. The same test (Scream-P100's own `bench.py`, one conversation,
64K context) on the same two cards, one engine at a time, tokens per second:

| test | Project Neo 1.2.0 | [Scream-P100](https://github.com/Megla123/Scream-P100) a1e6ca2 | [TK-P100](https://github.com/JahadTK/TK-P100) 2abc900 |
| --- | ---: | ---: | ---: |
| writing, fresh text | 170.6 | 158.5 | 149.6 |
| code edits | 364 | 325 | 308 |
| doc edits | 392 | 344 | 333 |
| reading a 38.8K-token prompt | 2,434 | 2,183 | 1,884 |
| writing after the long read | 137.0 | 129.3 | 131.4 |

Project Neo was measured on 26 December 2026, Scream-P100 on 22 December and TK-P100 on 9 December; newer versions of either may be faster.

## Perplexity against llama.cpp

512-token chunks, the second half of each chunk scored (llama-perplexity's method, `bench/ppl_compare.sh`), lower is better;
measured with 0.5.0:

| text | Project Neo | llama.cpp |
| --- | ---: | ---: |
| llama.cpp ggml-cuda source (`bench/texts/ggml-cuda-12.files`) | 2.2014 | 2.2022 ± 0.031 |
| Vim's `version9.txt` | 3.3893 | 3.3880 ± 0.052 |

The full-text figures for 0.7.0's drafting windows are on [[Numerics]].

## Swift against ISTA

The two IQ3_XXS files (see [[Installation]]), on one card with the same settings. Thinking was measured on 54
prompts with reasoning on (greedy, effort xhigh): the 24 reasoning prompts of `bench/hesitation_prompts.json` and 30
original prompts with known answers (`bench/known_answers.json`), tokens counted with the model's tokenizer
(`bench/variants.py`). Measured with 1.0.0.

![Swift against ISTA on one Tesla P100](https://raw.githubusercontent.com/JahadTK/Project-Neo/main/docs/images/neo-swift.png)

| | Swift | ISTA |
| --- | ---: | ---: |
| reasoning tokens per answer, mean / median | 712 / 192 | 1,014 / 244 |
| reasoning tokens, the 24 open tasks | 1,453 | 2,108 |
| reasoning tokens, the 30 known-answer tasks | 120 | 139 |
| answer tokens after the reasoning, mean | 511 | 606 |
| time to the whole answer, mean | 10.4 s | 13.4 s |
| known answers right | 30 of 30 | 30 of 30 |
| perplexity, ggml-cuda source / Vim's `version9.txt` | 2.1832 / 3.3216 | 2.2014 / 3.3893 |
| writing, fresh text / a code edit | 114.7 / 196.2 | 115.3 / 196.5 |

Swift's makers report about half the thinking on their benchmarks. On these prompts Swift reasoned 30% less on average
(shorter on 32 of 54; the per-prompt ratio has a median of 0.94), wrote shorter answers and was done 22% sooner, with every
known answer right for both. The mean depends on a few long answers: with 0.5.1 the same test gave 7% less reasoning and 12% less time. Its perplexity is
slightly lower on both texts. The speed is the same, as it should be with the same engine.

## How it was measured

- **Speed**: upstream Scream-P100's `bench/bench.py` (Megla123/Scream-P100), one slot. Its tests: `fresh` (12 new
  prompts, 300 tokens each, greedy, reasoning low), `edit` (the model repeats a Python file and a Markdown file with a
  small change; drafting pays here), `long` (one cold read of ~38.8K tokens, then up to 200 tokens). `bench/matrix.py` runs them for every model, and measures the
  2K and 8K prompts, long and several conversations itself.
- **Clean A/B on one card**: a freshly started server for each run, the builds alternating (A B A B), the mean of two
  to four runs, as each table says (`bench/ab.sh`, `bench/abn.sh`, `bench/prompt_ab.sh`). Warm: the n-gram table already in the page cache. The loop
  guard is off for speed runs.
- Nothing else was running on the machine during Project Neo's runs. A 2K prompt varies a few percent from start to start.
- **Several cards**: three P100s (the third on PCIe x8), 64K context, greedy, `bench/cards.py`: N identical conversations
  started together, one per card, streamed. Each one's decode rate comes from the server's timings; the sum is counted
  over the common decode window with the model's tokenizer. Two clean runs per card count (prompt reading: three), a fresh server for each.
- **Machine**: Core i9-7900X, 92 GB DDR4, P100 at PCIe x16. The 2-card engines were measured one at a time on the same
  machine, the day before the 0.5.0 runs.

## What to expect on your machine

- Writing is about 115 tokens/s on one card for fresh text with the default file, greedy, about 105 at the model's own sampling settings, and about 200 in edits. Copies on more cards
  each add their own rate (345 on three), not speed to a single answer; two linked cards make one answer faster.
- One card reads about 1,090 tokens/s, so a prompt of 60K tokens takes just under a minute; two linked cards read about twice as fast.
- With `ngram = drive`, expect a few percent less while the table is cold. See [[Memory and the n-gram table]].
