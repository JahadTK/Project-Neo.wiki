# Several conversations on one card

Since 0.10.0 a card can serve several conversations side by side instead of one after the other. It is **off by default**:
with `slots` at 1, a card serves one request at a time and the others wait, as before.

```bash
./neo load ista 0 --slots 2 --switch   # 1 to 4, for this model
./neo config slots 2                   # for every model from its next load on
```

Or on the [[Web page]]: "Load a model" or "Change", "Conversations at once". `./neo setup --slots 2` does it for a script.

## When to use it, and when not

**Use it** when several people or programs share one card. Nobody waits while a slot is free: a short question is
answered while a long answer is written or a long prompt is read, and the card writes more in total.

**Leave it at 1** when

- **one person has one chat at a time.** Nothing gets faster, and each extra slot takes some of the card's memory;
- **you want the fastest single answer.** Each conversation is slower while others run;
- **the load is coding agents.** They gain little. Their edits are drafted in windows of 9 to 16 tokens, and such steps are not
  shared. Two agents at once took 302 and 284 seconds instead of 310 and 330;
- **the context has to be very large.** It must fit once for each slot ([below](#context-and-memory)).

## What to expect

The speeds are from 1.2.0 (rows marked ¹ and the shares of work: 1.0.0), the waiting times from 0.10.0 or its development builds, in tokens per second unless the table says seconds or ms. What each test did is said with its table.

### Everyone writes

One to four conversations, greedy, 128K context, each past its prompt; measured while all of them write. All together, with short prompts / at 13K to 17K tokens of context:

| conversations writing at once | 1 | 2 | 3 | 4 |
| --- | ---: | ---: | ---: | ---: |
| Q4_K_XL, two cards | 201 / 187 | 218 / 196 | 241 / 214 | 239 / 214 |
| IQ3_XXS, two cards | 202 / 190 | 217 / 204 | 242 / 226 | 244 / 225 |
| IQ2_S, two cards ¹ | 182 / 169 | 200 / 181 | 231 / 206 | 234 / 208 |
| IQ3_XXS, one card | 166 / 144 | 172 / 152 | 188 / 166 | 190 / 166 |
| IQ2_S, one card ¹ | 141 / 125 | 148 / 133 | 160 / 142 | 159 / 141 |
| Q4_K_XL, one card ¹ | 81 / 76 | 77 / 73 | 79 / 75 | 77 / 75 |

| IQ3_XXS on one card | 1 | 2 | 3 | 4 |
| --- | ---: | ---: | ---: | ---: |
| work done, one alone = 1 (short / longer context) | 1 | 1.20 / 1.18 | 1.23 / 1.23 | 1.28 / 1.31 |
| longest pause between two pieces of text, short prompts | 35 ms | 59 ms | 75 ms | 96 ms |
| **Q4_K_XL on two cards**: work done | 1 | 1.26 / 1.22 | 1.35 / 1.32 | 1.44 / 1.44 |

![One to four conversations writing at once](https://raw.githubusercontent.com/JahadTK/Project-Neo/main/docs/images/wiki/neo-slots-writing.png)

The conversations share the steps of the model, so the cards do more work than for one. "Work done" compares each conversation with its own speed alone, on the same text.

**The sums grow by less, and can even stand still.** They also depend on what is written: of the four texts here two are code, which
drafts well, and two are prose. The first is code, so the second brings the average down
while the card does more. In `bench/slots.py`, whose sum runs from the first request to the end of the last answer, two conversations
write 129 tokens/s together and the first of them alone 134 (0.11.0). Yet both answers are there after 6.2 seconds, against about 7 (calculated) one after
the other; four after 10.9 seconds instead of about 14.

**The shares are not equal.** Everyone gets the same number of steps, not the same number of tokens, so a conversation whose
drafts are accepted more often writes more tokens per second. With two, one had about 70% and the other about 50% of its speed
alone; with three each had 34 to 45%, with four 28 to 37%.

### One reads a long prompt while others write

A long prompt no longer stops the answers being written. It is read in the same 2,048-token parts as always, and between
the model's 40 layers the writing conversations get their steps. A fresh prompt of 50K tokens, next to one conversation that
writes at about 14K tokens of context; 128K context, two slots; read + written, for each `balance`:

| reading + writing, tokens per second | `writing` | `balanced` | `reading` |
| --- | ---: | ---: | ---: |
| Q4_K_XL, two cards | 902 + 126 | 1,404 + 75 | 1,876 + 33 |
| IQ3_XXS, two cards | 905 + 121 | 1,399 + 75 | 1,861 + 31 |
| IQ2_S, two cards ¹ | 877 + 112 | 1,347 + 69 | 1,806 + 30 |
| IQ3_XXS, one card | 459 + 95 | 718 + 58 | 941 + 24 |
| IQ2_S, one card ¹ | 455 + 80 | 705 + 49 | 922 + 21 |
| Q4_K_XL, one card ¹ | 232 + 45 | 359 + 26 | 475 + 9 |

The split is the same with three and four conversations. Four slots, all together:

| prompts read + answers written | `writing` | `balanced` | `reading` |
| --- | ---: | ---: | ---: |
| Q4_K_XL, two cards: 1 + 3 | 862 + 120 | 1,328 + 75 | 1,754 + 33 |
| Q4_K_XL, two cards: 2 + 2 | 871 + 101 | 1,337 + 68 | 1,765 + 30 |
| Q4_K_XL, two cards: 3 + 1 | 869 + 112 | 1,347 + 70 | 1,787 + 29 |
| IQ3_XXS, one card: 1 + 3 | 455 + 88 | 694 + 54 | 913 + 23 |
| IQ3_XXS, one card: 2 + 2 | 451 + 79 | 699 + 51 | 916 + 22 |
| IQ3_XXS, one card: 3 + 1 | 446 + 80 | 693 + 50 | 915 + 22 |

Several prompts with nobody writing are read as fast together as one alone.

![Reading and writing at the same time, for each balance](https://raw.githubusercontent.com/JahadTK/Project-Neo/main/docs/images/wiki/neo-slots-balance.png)

At `balanced`, a writer waits about 70 ms at most between two pieces of text while a part is read, and 150 to 240 ms once
for each part, where one ends and the next begins.

### Two chats, two agents

Both at 64K context with two slots, against 0.9.0, which serves them in turns:

| two at once | 0.9.0 | two slots |
| --- | ---: | ---: |
| two chats, five questions each about a text of about 6K tokens: until both are done | 61 to 62 s | 44 to 45 s |
| two coding agents in a loop of tool calls: each one's time | 310 and 330 s | 302 and 284 s |

In the chats, a question was answered after 0.2 to 1.3 seconds instead of 1 to 9.

## Who waits: `balance` and `prompt_order`

Two settings say who goes first. **They change who waits, never an answer.** On the web page they apply at once; changed with
`./neo config`, after `./neo restart`. With one slot they do nothing.

**`balance`**: one reads a prompt while others write. How much of the card's time do the writers keep?

| value | who waits |
| --- | --- |
| `writing` | the new prompt: it gets about 40% of the time, the answers being written about 60% |
| `balanced` (default) | both a little: the prompt gets about 63% |
| `reading` | the answers being written: the prompt gets about 83% |

**`prompt_order`**: several prompts wait to be read. Whose part is next?

| value | who waits |
| --- | --- |
| `shortest` (default) | the long ones: the prompt with the least left to read goes next. One that was passed over eight times gets a part all the same, so none waits forever |
| `turns` | everybody alike: a part of each in turn. All prompts move on, and all finish late |
| `order` | the later ones: one prompt after the other, as they came |

Prompts of 60K tokens sent together, no one writing, 80K context, four slots; seconds until the first word:

| | 0.9.0 | `shortest` | `turns` | `order` |
| --- | ---: | ---: | ---: | ---: |
| a prompt of about 1K tokens, 5 seconds after three long ones | 182 | 2 | 6 | 177 |
| four long prompts together, the first and the last to be ready | 67 and 250 | 87 and 260 | 221 and 246 | 61 and 260 |

## Context and memory

**Each slot has the whole context**, not a part of it. A card's memory therefore limits how long it can be. What takes the memory is
an index: with a long context the model searches all of the conversation at every token, so an index of the whole of it has to stay
on the card. Since 1.0.0 the setting `index_bits` says how precisely it is kept, and that raises or lowers the longest context of each
conversation:

| Conversations at once | 32 bits | 16 bits | 8 bits |
| ---: | ---: | ---: | ---: |
| 1 | 1M | 1M | 1M |
| 2 | 467K | 903K | 1M |
| 3 | 283K | 549K | 991K |
| 4 | 187K | 361K | 669K |

(1.0.0 and 1.1.0 offered 925K for two at 16 bits and 1,017K for three at 8 bits, which did not load.)

- **`auto`, the default**, takes 16 bits, or 8 where 16 do not fit on the cards (also when another program holds some of one). 16 bits recall as
  well as 32 and leave more of the card for reading: with three conversations of 256K, prompts are read at 1,060 instead of 750 tokens a second.
  The choice is made once at the start, for all cards. `./neo status`, the log and the web page show it.
- `./neo config index_bits 32` (or 16, 8) fixes it. 32 gives the same answers as 0.11.0 to the last bit. A context that does not fit is then refused when you set it, with what would fit.
- **When the precision changes, conversations stored on the drive are read again**, not continued.
- **What fewer bits do.** Only the index is rounded, never the text or the K/V rows the model reads. How it did in our tests is in [[Numerics]].

The web page greys out the contexts that do not fit with the memory that is free now, and says why.

- **On the card**, the slots divide what the model leaves free. Each keeps its newest tokens there; older ones are in system memory and
  are read from it as needed, as with any long context ([[Long conversations]]).
- **Large combinations read prompts in smaller parts.** Four slots at 64K still read 2,048 tokens at a time, four at 128K read 1,024,
  which is a few percent slower ([[Performance]]). `./neo status` shows the number. Conversations stored on the drive with another number
  are read again, not continued.
- **System memory**: about 1.3 GB for every 100K tokens of each conversation (1.2 GB with 8 bits), running or set aside, **for all cards
  together**: three cards with two full conversations of 1M each take 78 GB. `./neo config`, `./neo start` and the web page warn when that
  is more than is free, or when the 42 GB n-gram table would no longer fit beside them; then it is partly read from the drive, which writes more
  slowly. Conversations that are set aside belong to the card, not to a slot: any slot goes on with them.

## With several cards

`slots` counts for each card: three cards with two slots serve six conversations. A request goes

1. to the card that serves the fewest conversations at that moment, so the cards fill up evenly;
2. of cards that are equally busy, to the one that has its conversation;
3. there to the slot that has it, or to the one unused for longest.

If that is not the card the conversation is on, the conversation is handed over and goes on there, without being read again. See [[Several cards]].

## What stays the same

- **The answers.** A conversation's steps are computed as if it were alone: the same tokens and the same log-probabilities, to the
  last bit, whatever runs next to it, in every order and balance (`engine/tests/test_slots.cu`, `server/tests/test_slots.py`).
  Two things that could always change an answer's last bits still can: draft lengths follow costs measured at each start
  ([[Numerics]]), and a conversation of fewer than 256 tokens is not set aside. If others take its slot it is read again.
- **The same request several times at once** (several samples of one prompt, parallel agents) runs side by side, and its
  prompt is read once.
- **More requests than slots** wait in the order they came.

## Watching it

The [[Web page]] has a tile for each slot of a card, with its speeds, context and progress. `GET /metrics` has `neo_card_slots`,
`neo_card_conversations_running`, `neo_card_steps_total` and `neo_card_shared_steps_total` (steps that several conversations
shared); see [Metrics](API#metrics).

The figures above come from `bench/mixes.py` and `bench/chat_turns.py`, and the agents from `server/tests/agent_loops.py`.
