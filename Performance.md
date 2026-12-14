# Performance

All numbers are from one Tesla P100-PCIE-16GB at stock clocks (1328 MHz, 175 W limit), tokens per second, unless stated
otherwise.

## One card, against llama.cpp

| test | Project Neo, 64K context | llama.cpp d264076 | ratio |
| --- | ---: | ---: | ---: |
| writing, fresh text | 101.1 | 44.4 | 2.3x |
| code edits (a .py file repeated with a change) | 157.7 | 57.7 | 2.7x |
| doc edits (a .md file repeated with a change) | 164.5 | 62.0 | 2.7x |
| reading a 38.8K-token prompt | 920 | 395 | 2.3x |
| writing after the long read | 86.7 | 33.1 | 2.6x |
| reading a 2K / 8K-token prompt | 854 / 918 | 522 / 506 | 1.6x / 1.8x |

llama.cpp is upstream commit d264076 on the same card with the same model file, built for `sm_60` with CUDA 12.6, with its
MTP drafting on. Project Neo drafts with the model's MTP block and with n-gram lookup.

> Drafted tokens are accepted only when they match the model's own choice, but draft windows add up their floating-point
> sums in a different order from single-token decoding, partly in half precision, so greedy text can occasionally differ
> from a run without drafting.

## Several cards

N identical conversations at once, one per card, 64K context, greedy (`bench/cards.py`), the mean of two clean runs:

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

- **decode rate** is what one answer is written at: the tokens it generated divided by the time spent generating them,
  measured per request by the server. Prompt reading is not in it. It is the same on one card and on three, because a
  request never spans cards.
- **sum of the decode rates** is what all the cards write together: every token generated inside the common decode
  window, divided by the window's length. The window runs from the moment the last conversation produced its first token
  to the moment the first one produced its last, so all of them are decoding and none is reading its prompt.
- **prompt reading** is a separate rate (prompt tokens over the time to the first token) and is in neither column.

> **Correction (0.5.1).** 0.5.0 gave 275 tokens/s for three cards. That figure was tokens over wall time with prompt
> reading counted in, not the decode rates summed. Measured properly, the decode rates of three cards sum to 304 tokens/s
> on the fresh test (283 on a long answer). End to end, prompt reading included, the same fresh test gives 271.

![Decode rate of each conversation and the sum of the decode rates as the cards are added](https://raw.githubusercontent.com/JahadTK/Project-Neo/main/docs/images/neo-unity-scaling.png)

The third card is on PCIe x8 and is as fast as the two on x16 (100.7 tokens/s fresh, 94.6 long, alone). See [[Several cards]].

## Handover

| conversation | moved between cards | read again |
| --- | ---: | ---: |
| 50,000 tokens | 7 ms | none (50,049 tokens reused) |
| 250,000 tokens | 35 ms | none (250,049 tokens reused) |

## Long context

With the context really full, measured once each while other jobs were running:

| tokens already in the conversation | reading | writing |
| --- | ---: | ---: |
| 131K | 878 | 89 - 109 |
| 262K | 828 | 87 - 90 |
| 512K | 781 | 74 - 84 |
| 760K | 734 | 70 - 73 |

See [[Long conversations]].

## Perplexity

512-token chunks, the second half of each chunk scored (llama-perplexity's method):

| text | Project Neo | llama.cpp |
| --- | ---: | ---: |
| llama.cpp ggml-cuda source | 2.2014 | 2.2022 ± 0.031 |
| Vim's `version9.txt` | 3.3893 | 3.3880 ± 0.052 |

## Swift against ISTA

The two model files setup offers (see [[Installation]]), on one card with the same settings. Thinking: 54 prompts with
reasoning on (greedy, effort xhigh), the 24 reasoning prompts of `bench/hesitation_prompts.json` and 30 with known answers
(`bench/known_answers.json`), measured with `bench/variants.py`.

![Swift against ISTA on one Tesla P100](https://raw.githubusercontent.com/JahadTK/Project-Neo/main/docs/images/neo-swift.png)

| | Swift | ISTA |
| --- | ---: | ---: |
| reasoning tokens per answer, mean / median | 795 / 192 | 851 / 236 |
| reasoning tokens, the 24 open tasks | 1,579 | 1,731 |
| reasoning tokens, the 30 known-answer tasks | 169 | 146 |
| answer tokens after the reasoning, mean | 522 | 643 |
| time to the whole answer, mean | 12.7 s | 14.4 s |
| known answers right | 30 of 30 | 30 of 30 |
| perplexity, ggml-cuda source / Vim's `version9.txt` | 2.1832 / 3.3216 | 2.2014 / 3.3893 |
| decode rate, fresh text / a 2,048-token answer | 100.8 / 93.2 | 101.3 / 94.6 |

Swift's makers report about half the thinking on their benchmarks. Here it reasoned 7% less on average (shorter on 34 of
54 prompts) and was done 12% sooner, with every known answer right for both; on the easy known-answer prompts it reasoned
a little more. Same speed, as expected with the same engine.

## How it was measured

- **Speed**: Megla123/Scream-P100's `bench/bench.py`, one slot. Its tests: `fresh` (12 new prompts, 300 tokens each, greedy,
  reasoning low), `edit` (the model repeats a Python file and a Markdown file with a small change), `long` (one cold read of
  ~38.8K tokens, then up to 200 tokens). The 2K and 8K prompt rates come from `bench/ctx_speed.py`.
- **Clean A/B on one card**: a freshly started server for each run, the builds alternating (A B A B), the mean of two runs.
  Warm: the n-gram table already in the page cache. The loop guard is off for speed runs.
- **Several cards**: three P100s (the third on PCIe x8), 64K context, greedy, `bench/cards.py`: N identical conversations
  started together, one per card, streamed. Each one's decode rate comes from the server's timings; the sum is counted
  over the common decode window with the model's tokenizer. Two clean runs per card count, a fresh server for each,
  nothing else running on the machine (14 Dec 2026).
- **Machine**: Core i9-7900X, 92 GB DDR4, P100 at PCIe x16.

## What to expect on your machine

- Decode is about 100 tokens/s on one card; each card adds its own decode rate (about 300 tokens/s summed on three), not
  speed to a single answer.
- Reading a long prompt is fast (about 900 tokens/s), but a very long prompt still takes time: 60K tokens about a minute.
- With `ngram = drive`, expect a few percent less while the table is cold. See [[Memory and the n-gram table]].
