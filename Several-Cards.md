# Several cards

```bash
./neo setup --multi-gpu 0,1,2      # or later: ./neo config gpus 0,1,2 && ./neo restart
```

Each card keeps a **complete copy of the model**, so a request never spans cards: its speed is the single-card speed, and
the cards add up. There is no limit in the server; use as many cards as the computer has.

## What it gives you

320-token answers, 64K context:

| cards | conversations at once | decode rate | per answer | all of them together |
| --- | ---: | ---: | ---: | ---: |
| 1 | 1 | 98 tokens/s | 3.4 s | 94 tokens/s |
| 1 | 3 | 98 tokens/s | 6.9 s | 92 tokens/s |
| 2 | 2 | 98 tokens/s | 3.5 s | 185 tokens/s |
| 3 | 3 | 98 tokens/s | 3.5 s | 275 tokens/s |
| 3 | 1 | 98 tokens/s | 3.4 s | 93 tokens/s |
| 2 | 6 | 97 tokens/s | 7.0 s | 181 tokens/s |
| 3 | 6 | 97 tokens/s | 5.3 s | 272 tokens/s |

Two different numbers, and they must not be confused:

- **decode rate** is what one answer is written at, the figure [[Performance]] advertises. It is the same on one card and
  on three, because a request never spans cards.
- **all of them together** is the tokens of every conversation divided by the wall time, prompt reading included. It is
  the throughput of the whole server, which is what several cards are for.

Read the table by row: **one** conversation decodes at 98 tokens/s and the server does 94, on one card or three — there
is nothing to add. **Three** conversations decode at 98 each on one card too, but they queue (6.9 s per answer) and the
server manages 92 in all; on three cards they run side by side (3.5 s per answer) and the server manages 275, which is
3.0x. **The cards add throughput, not latency.**

With more conversations than cards they wait their turn, and the cards still add up.

## Conversations move between cards

A conversation parked on a card that is now busy with another one is **handed to a free card** and continues there:

| conversation | handed over | read again |
| --- | ---: | ---: |
| 50,000 tokens | 7 ms | none (50,049 tokens reused) |
| 250,000 tokens | 35 ms | none (250,049 tokens reused) |

The answer is the same as if the conversation had never moved. If it cannot be handed over (it was evicted, or too little of
it matches), the new card reads the prompt again: correct, just slower.

## How it works

- **One process, one worker thread per card**, each with its own complete model in that card's VRAM.
- **One conversation store for all cards** (pinned system memory, 4,096-token pages), so a parked conversation is a list of
  pages any card can pick up. The 41 GB n-gram table is shared and counted once.
- **Routing**: the server decides which card serves a request by the conversation it belongs to. The key is the first 512
  tokens after the system prompt, or an `X-Conversation-Id` header if the client sends one. That is only a hint: the engine
  still matches conversations by their longest common token prefix, so a wrong hint costs a handover, never a wrong answer.
- **Requests are served in the order they arrived**, as before.

## Watching it

`./neo status` shows one line per card, with the requests each served and the conversations it took over or handed on.
`NEO_POOL_DEBUG=1` logs every routing decision and handover to the server log.

## Things to know

- **Memory**: the n-gram table is counted once, but each card needs its own 16 GB of VRAM. Host memory for conversations
  is one budget for all cards (`conversations_ram`).
- **A card that fails to load stops the start**, and the message names the card. A half-working pool would silently halve
  the throughput.
- **One card behaves exactly as before**: the same speed and the same answers.
