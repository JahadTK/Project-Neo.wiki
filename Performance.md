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

320-token answers, 64K context. **Decode rate** is what one answer is written at; **throughput** is every conversation's
tokens over the wall time, prompt reading included.

| cards | conversations at once | decode rate | per answer | throughput |
| --- | ---: | ---: | ---: | ---: |
| 1 | 1 | 98 | 3.4 s | 94 |
| 1 | 3 | 98 | 6.9 s | 92 |
| 2 | 2 | 98 | 3.5 s | 185 |
| 3 | 3 | 98 | 3.5 s | 275 |
| 3 | 1 | 98 | 3.4 s | 93 |
| 2 | 6 | 97 | 7.0 s | 181 |
| 3 | 6 | 97 | 5.3 s | 272 |

1.99x on two cards, 2.98x on three. Per-answer speed is the same on every card count. See [[Several cards]].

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

## How it was measured

- **Speed**: Megla123/Scream-P100's `bench/bench.py`, one slot. Its tests: `fresh` (12 new prompts, 300 tokens each, greedy,
  reasoning low), `edit` (the model repeats a Python file and a Markdown file with a small change), `long` (one cold read of
  ~38.8K tokens, then up to 200 tokens). The 2K and 8K prompt rates come from `bench/ctx_speed.py`.
- **Clean A/B on one card**: a freshly started server for each run, the builds alternating (A B A B), the mean of two runs.
  Warm: the n-gram table already in the page cache. The loop guard is off for speed runs.
- **Several cards**: three P100s (the third on PCIe x8), 64K context, 320-token answers, greedy. N conversations started
  together, each on its own thread, so they really overlap.
- **Machine**: Core i9-7900X, 92 GB DDR4, P100 at PCIe x16.

## What to expect on your machine

- Decode is about 100 tokens/s on one card; the cards add throughput, not latency.
- Reading a long prompt is fast (about 900 tokens/s), but a very long prompt still takes time: 60K tokens about a minute.
- With `ngram = drive`, expect a few percent less while the table is cold. See [[Memory and the n-gram table]].
