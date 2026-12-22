# Several cards

```bash
./neo setup --multi-gpu 0,1,2      # or later: ./neo config gpus 0,1,2 && ./neo restart
```

Each card keeps a **complete copy of the model**, so a request never spans cards: it decodes at the single-card speed, and
the cards' decode rates add up. There is no limit in the server; use as many cards as the computer has.

## Adding and taking off cards while it runs

Since 0.6.1 cards are added and taken off **while the server runs**, from the [[Web page]]:

- **"Load the model here"** on a free P100: the model loads there in about 15 seconds while the other cards keep writing at
  full speed (measured with 0.6.1: 92 tokens/s on the card already serving, against 91 alone);
- **"Unload the model"** on a loaded card: the card finishes the answer it is writing, then hands its
  conversations to the others, which continue them without reading them again;
- the **Cards** setting on the Advanced tab does either.

The last card is taken off only on a server started with `load_at_start = off`, or with `idle_unload` on (0.11.0, 1.0.0, [[Everyday use]]). `gpus` in `neo.conf` follows the change. Since 0.6.1 the server always runs as the
several-card server, also on one card, with the cards numbered as `nvidia-smi` numbers them.

## What it gives you

N identical conversations (or prompts) at once, one per card, 64K context (`bench/cards.py`), 0.10.2, two runs each
(reading: three, with 0.9.0, whose prompt reading 0.10.2 keeps). Each cell is the rate of each conversation or prompt / the sum of the rates, in tokens/s:

| | 1 card | 2 cards | 3 cards |
| --- | --- | --- | --- |
| writing, fresh text, 300 tokens, greedy | 113.9 / 113.8 | 113.9 / 227.5 | 114.4 / 341.9 (3.00x) |
| the same at the model's sampling (1.0 / 0.95 / 20) | 101.9 / 101.8 | 102.5 / 204.4 | 102.6 / 306.8 (3.01x) |
| writing a long answer, 2,048 tokens, greedy | 102.1 / 102.0 | 102.3 / 204.8 | 101.8 / 305.4 |
| reading a fresh 60K-token prompt (0.9.0) | 1051 / 1051 | 1050 / 2099 | 1045 / 3135 (2.98x) |

What the two figures mean, and what is left out of both:

- **decode rate** is what one answer is written at: the tokens it generated divided by the time spent generating them,
  measured per request by the server. Prompt reading is not in it. It is the same on one card and on three, because a
  request never spans cards.
- **sum of the decode rates** is what all the cards write together: every token generated inside the common decode
  window, divided by the window's length. The window runs from the moment the last conversation produced its first token
  to the moment the first one produced its last, so all of them are decoding and none is reading its prompt.
- **prompt reading** is a separate rate (prompt tokens over the time spent reading them) and is in neither of the writing
  rows. Its sum is taken the same way, over the window in which every card is reading: from the moment the last one has
  begun to the moment the first one is done.

Measured end to end instead (all tokens over the wall time, prompt reading included), the figure is lower, because each
round also waits for the prompts to be read. The figures before 0.7.0, the end-to-end figure, and the correction of
0.5.0's 275 tokens/s are on [[Performance]].

![Writing and prompt reading on one, two and three cards: the rate of each conversation or prompt, and the sum](https://raw.githubusercontent.com/JahadTK/Project-Neo/main/docs/images/neo-unity-scaling.png)

**The cards add up; a single answer or prompt does not get faster.** One conversation on three cards is written at the same
~114 tokens/s as on one card (greedy).

The third card of the test machine sits on PCIe x8 and is as fast as the two on x16. Greedy answers can occasionally
differ by a few words between cards in the fresh case, through drafting (see [[Numerics]]); the token counts stay the
same.

The measurements are from three cards because that is how many the test machine has; there is no limit in the server.
Each card is a worker with its own copy of the model, so the sum of the decode rates grows with the number of
cards until the computer runs out of cards, PCIe lanes or memory for the shared conversation store.

With more conversations than cards the others wait their turn, and the cards still add up. Or let each card serve
[[Several conversations]] at once (since 0.10.0): three cards with two slots serve six.

## Conversations move between cards

A conversation parked on a card that is now busy with another one is **handed to a free card** and continues there:

| conversation | handed over | read again |
| --- | ---: | ---: |
| 50,000 tokens | 7 ms | none (50,049 tokens reused) |
| 250,000 tokens | 35 ms | none (250,049 tokens reused) |

![A conversation moves to a free card](https://raw.githubusercontent.com/JahadTK/Project-Neo/main/docs/images/neo-unity-handover.png)

The move itself, from `/stats`, with a 768K context on two cards (0.5.0). The times are in **milliseconds**, thousandths of a second,
also in the picture. Reading 250,000 tokens again would take about 4 minutes at 0.9.0's speed.

The answer is the same as if the conversation had never moved (from 0.6.0 to 0.8.0 one index key could be wrong after a
move, see [[Long conversations]]; fixed in 0.9.0). If it cannot be handed over (it was evicted, or too little of
it matches), the new card reads the prompt again: correct, just slower.

### Which conversation goes when memory is short

All cards share one memory budget for conversations that are set aside. When it runs out, the one used longest ago goes
first, whichever card it is on: to the drive if storage is on, else it is dropped and read again when it comes back. A
conversation counts as used when it last read a prompt or wrote a token. Since 0.8.0 that holds across cards; before, a
card first gave up its own conversations, however recent. Each one is logged as it goes, for example:

```
neo: evicted: parked conversation of 5096 tokens, last used 33.03 s ago, card 2, by the pre-prefill check: to the drive (memory 1.03 GB used, 0.00 GB being written, budget 1.30 GB)
```

Measured on two cards with a small budget (`bench/evict_cards.py`, four seeded runs each way): 93 of 93 with storage on
and 84 of 84 without were the one used longest ago.

## How it works

- **One process, one worker per card** (one per slot, with several slots), each card with its own complete model in that card's VRAM.
- **One conversation store for all cards** (pinned system memory, 4,096-token pages), so a parked conversation is a list of
  pages any card can pick up. The 41 GB n-gram table is shared and counted once.
- **Routing**: which card serves a request is decided by its tokens, see [below](#which-card-serves-a-request).
- **Requests are served in the order they arrived.** One may start before an earlier one only on a card that the earlier one has
  left free to wait for its own.
- **The cards keep `nvidia-smi`'s numbers** inside the server (since 0.6.1; before, a list such as `1,2` was renumbered
  to `0,1`).

## Which card serves a request

Since 0.10.0 the server asks every card whether it has the conversation that the request's tokens go on with:

1. **the card that has it,** if it is free: the conversation goes on there at once;
2. **any free card,** if that one is busy. The conversation is handed over;
3. **the same conversation is being served right now** (the same request sent twice, or a follow-up that did not wait for the
   answer): the server waits for that card only while that is likely to be quicker than reading the prompt again on a free one;
4. **no card is free:** the request waits for the first one.

With several slots on each card nobody waits while a slot is free, and the card with the fewest running conversations goes first
([[Several conversations]]).

**What was wrong before.** Until 0.9.0 the server told conversations apart by 512 tokens only: the first after a long system
prompt, or of the whole prompt. Agents that begin with the same system prompt and tools looked like one conversation, and were served in turn
on one card while another was free. Two such agents on two cards, with prompts of 5,000 tokens and answers of 300:

| the second agent's first token | 0.9.0 | 0.10.0 |
| --- | ---: | ---: |
| first turn | 12 s | 4.7 s |
| later turns | 1.6 to 8 s | 0.1 to 0.5 s |

If you worked around it with an `X-Conversation-Id` header, you can leave it out: the tokens decide. One card was never affected.

## Watching it

`./neo status` shows one line per card, with the requests each served and the conversations it took over or handed on.
`NEO_POOL_DEBUG=1` logs every routing decision and handover to the server log.

## Things to know

- **Memory**: the n-gram table is counted once, but each card needs its own VRAM. 12 GB and 16 GB cards can serve one port together ([[12 GB cards]]). Host memory for conversations
  is one budget for all cards (`conversations_ram`).
- **A card that fails to load stops the start**, and the message names the card. A half-working pool would silently halve
  the throughput.
- **One card runs the same server** since 0.6.1, so a second card can be added later without a restart.
- **Forced tool calls** (`tool_choice` with several tools) are chosen on the card that serves the request; before 0.6.1
  they were chosen on the first card's engine.
