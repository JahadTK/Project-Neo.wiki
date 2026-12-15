# Several cards

```bash
./neo setup --multi-gpu 0,1,2      # or later: ./neo config gpus 0,1,2 && ./neo restart
```

Each card keeps a **complete copy of the model**, so a request never spans cards: it decodes at the single-card speed, and
the cards' decode rates add up. There is no limit in the server; use as many cards as the computer has.

## Adding and taking off cards while it runs

Since 0.6.1 cards are added and taken off **while the server runs**, from the [[Web page]]:

- **"Load the model here"** on a free P100: the model loads there in about 15 seconds while the other cards keep writing at
  full speed (measured: 92 tokens/s on the card already serving, against 91 alone);
- **"Take the model off this card"** in a card's pop-up: the card first hands its conversations to the others, which
  continue them without reading them again;
- the **Cards** setting on the Advanced tab does either.

The last card is never taken off. `gpus` in `neo.conf` follows the change. Since 0.6.1 the server always runs as the
several-card server, also on one card, with the cards numbered as `nvidia-smi` numbers them.

## What it gives you

N identical conversations at once, one per card, 64K context, greedy, the mean of two clean runs:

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

What the two columns mean, and what is left out of both:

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

**The cards add decode rate, not speed to a single answer.** One conversation on three cards is written at the same
~101 tokens/s as on one card.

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
- **The cards keep `nvidia-smi`'s numbers** inside the server (since 0.6.1; before, a list such as `1,2` was renumbered
  to `0,1`).

## Watching it

`./neo status` shows one line per card, with the requests each served and the conversations it took over or handed on.
`NEO_POOL_DEBUG=1` logs every routing decision and handover to the server log.

## Things to know

- **Memory**: the n-gram table is counted once, but each card needs its own 16 GB of VRAM. Host memory for conversations
  is one budget for all cards (`conversations_ram`).
- **A card that fails to load stops the start**, and the message names the card. A half-working pool would silently halve
  the throughput.
- **One card runs the same server** since 0.6.1, so a second card can be added later without a restart. Text answers
  are byte-identical to 0.6.0's.
- **Forced tool calls** (`tool_choice` with several tools) are chosen on the card that serves the request; before 0.6.1
  they were chosen on the first card's engine.
