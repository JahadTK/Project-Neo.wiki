# Loop guard

Small models sometimes fall into a loop and repeat a phrase or a block of text. Project Neo detects this and, by default,
nudges the model out of it. The guard works on the request's **generated tokens only**; the prompt never counts.

## The detector

About 0.4 us per token. At each generated position, the last 32 tokens must also end at an earlier position (3-gram index,
most recent of 32 candidates, within 4K tokens), and the text must be exactly periodic with that distance for
`max(2 x period, 256)` tokens — three or more verbatim copies.

Zero detections on 36 normal answers x 3 setups, long 14-40K-token reasoning, and real repetitive code and markdown tables
(~356K tokens).

## Modes

Per request: `"loop_guard": "mode"`, or an object with `mode`, `escalate` and detector fields (`span`, `min_rep`, `window`,
`mult`, `base`, `allowed`, `decay`). Server default `--loop-guard nudge --loop-escalate 8192` (env `SOLO_LOOP_GUARD`,
`SOLO_LOOP_ESCALATE`).

| mode | what it does |
| --- | --- |
| `off` | nothing runs, the plain engine (byte-identical) |
| `report` | `loop_detected` and `loop_stats` in the response, output unchanged |
| `nudge` | after a detection, a DRY-style penalty `mult x base^(min(m, 24) - 4)` (1.0, 1.75) on the one token that would extend the loop while the last `m >= 4` tokens follow the period; it lapses 512 tokens after the loop breaks. With `escalate` > 0, a loop still going that many tokens after detection, or detected again, ends the reasoning block (or stops the answer with `finish_reason: "loop"` outside reasoning) |
| `end_reasoning` | inside reasoning, emit `< /think>` at detection and let the model answer; outside, stop |
| `stop` | end with `finish_reason: "loop"` |

## With drafting

The guard state is computed from the token history at every position, verify rows included, so a draft window gets the
same penalties as one-token decoding. With no detection the output is **byte-identical to `off`** (36/36 answers,
`SOLO_CALIBRATE=0` for repeatable drafting).

## When to turn it off

Text that is *asked* to repeat verbatim ("write this line 150 times") is flagged after about 22 copies. Send
`"loop_guard": "off"` for such requests.

Speed benchmarks run with the guard off, so the numbers in [[Performance]] are the plain engine's.

## Seeing what it did

With any mode but `off`, the response carries `loop_detected` and `loop_stats` (mode, action, action token, first detection,
period, detections, nudged tokens, positions checked, guard time).
