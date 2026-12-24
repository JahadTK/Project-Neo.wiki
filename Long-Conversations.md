# Long conversations

```bash
./neo config context 768K            # or 1M
./neo restart
```

The context can be **64K, 128K, 256K, 512K, 768K or 1M** (1,048,576 tokens, the model's own limit; since 0.8.0). The newest part of the conversation is on the card; older parts are in
the computer's memory and are read from there as they are needed. Short prompts are as fast as with 64K.

With the context really full, in tokens per second, measured once each with 0.4.0 while other jobs were running. 0.7.0 made
writing faster and 0.9.0 reading; this was not measured again:

| tokens already in the conversation | reading | writing |
| --- | ---: | ---: |
| 131K | 878 | 89 - 109 |
| 262K | 828 | 87 - 90 |
| 512K | 781 | 74 - 84 |
| 760K | 734 | 70 - 73 |

Only what is new is read, so the wait for an answer depends on the new message, not on the conversation (also with 0.4.0; since
0.9.0 the waits are shorter):

| seconds until the answer starts | 2K new tokens | 8K | 32K |
| --- | ---: | ---: | ---: |
| after 100K tokens | 2.4 | 9.5 | 38 |
| after 512K tokens | 3.1 | 12.1 | 49 |

Reading 760K tokens at once took 17 minutes with 0.4.0. Codes hidden at four depths of a prompt of about 750K tokens were found 4 out
of 4 times.

**1M.** With a 1M context the card reads prompts 512 tokens at a time instead of 2,048 (the larger chunks do not fit next
to the index of a 1M context), and keeps 7.7K tokens of each layer when the context is full. With 0.9.0 a prompt of 992,966
tokens was read in 31 to 34 minutes (488 to 529 tokens a second, on three cards at the same time), and codes hidden at
four depths of it (2, 33, 66 and 97%) were found 4 out of 4 times: when it was read, when it came back from memory after
other conversations, and after a restart, when it came back from the drive (14 GB on a SATA SSD) in 34 to 37
seconds. **0.8.0 as released does not start with a 1M context** (it lacks about a megabyte of VRAM); there,
`./neo config context 1047552` starts. A full 1M conversation takes about 16 GB of system memory besides the n-gram table (14 GB of it the
conversation itself), so about 58 GB with the table in memory.

## Setting conversations aside

When a request belongs to another conversation, the current one is **set aside in memory** and continued later without
reading it again: coming back to 105K tokens takes about half a second instead of about 100 seconds. Conversations with the same
long system prompt share it. One answer is written at a time per card, unless you turn on [[Several conversations]]: then each of a
card's slots has a whole context, and a long one fits fewer times.

A prompt that leaves the conversation far back (an earlier message edited or regenerated, or a second question over the
same long document) continues from the last state snapshot before the point where it differs; snapshots are kept every
32K tokens. Since 0.8.0 this also works when that point is 4,096 tokens or more before the conversation's end: a
40K-token document asked a second question over its first 35.3K tokens reads 2,512 tokens (3.0 s) instead of all 35,280
(38.9 s; both measured with 0.8.0), with the same answer as a fresh server.

- `conversations_ram`: how much memory they may take, in GB. `auto` (default) is half of what is left next to the n-gram
  table and the system; `0` turns it off. The one unused for longest goes first, on any card (since 0.8.0; before, a card
  short of memory gave up its own conversations first, however recent).
- `conversations_disk`: GB on the drive for those that no longer fit, for all models together (the ones used longest ago go first); `0` (default) is off. These **survive a restart** (those of
  2,048 tokens or more). The files
  hold the text of your conversations, readable only by you; they are in `.neo/conversations` or
  `conversations_folder`. With several cards they share that one place, so a stored conversation continues on whichever
  card is free.

```bash
./neo config conversations_disk 50
```

**Deleting them (1.0.0).** `./neo forget`, or "Delete conversations…" on the web page (Advanced, Conversations), deletes every conversation that no request is
using: in memory, on the cards and on the drive, also those of another model file or setting, and the responses kept for
`previous_response_id`. It says how many there are and asks first. The server may run, with or without a model, or be stopped. `./neo config
conversations_days 30` deletes by itself what was not used for 30 days; it looks a minute after the start and then every hour. Only files with
exactly Neo's own names are deleted, never anything else in a folder you chose, and links are never followed. Your apps keep their own chats: one that
goes on later is read again from its start.

`GET /stats` shows what is set aside. A continued conversation goes on from exactly the same state as if it had never
been set aside (after a restart or a move to another card: since 0.9.0, see [below](#stored-conversations-and-new-versions)).
With drafting on, a long answer can still differ by a word after a restart, because draft lengths follow costs
measured at each start (see [[Numerics]]).

**How fast the drive needs to be.** A 97K-token conversation is 1.6 GB on the drive. Measured from a cold start (the files
not in memory): storing it took 3.6 s, and continuing it 3.7 s on a SATA SSD (Crucial MX500) and 1.9 s on an NVMe SSD,
against 110 s to read it again (all with 0.8.0; at 0.9.0's speed reading it takes about 92 s). Its next answers were the same as those of the same conversation never stored. A SATA SSD
is fine; a hard disk was not measured.

### Stored conversations and new versions

A stored conversation holds state that depends on the engine's arithmetic: its K/V rows, index keys and recurrent state.
Each file carries a fingerprint of everything those bits depend on: the model file, the engine's arithmetic, the batch, and
the engine switches that change results (`NEO_*`; not those that only say where things are kept or how much
is logged). A file whose fingerprint does not match is not continued: the conversation is read again when it comes back.
Such files stay on the drive and are ignored (the log says how many at the start), and they are the first to be deleted
when space is needed.

The arithmetic is measured, not numbered by hand (since 0.8.0): at load, each card runs a fixed 340-token input through
the paths that write what is stored (a prompt chunk, single tokens, and drafting windows of 4, 9, 12 and 15 tokens) and
hashes the K/V rows, index keys and recurrent state it leaves (about a second; `NEO_ARITH_PROBE=0` skips it, and then
nothing stored is continued). Any
change of the engine that alters a stored bit changes that hash, so the conversations an earlier version stored are read
again, and a version that leaves every bit alone keeps them.

- **1.0.0** keeps the context index with 16 bits by default, so **conversations stored by 0.11.0 are read again once**. With
  `./neo config index_bits 32` no arithmetic changes and they are continued. After any change of the precision they are read again ([[Several conversations]]).
- **0.10.0** changes no arithmetic, so **conversations stored by 0.9.0 are continued**, with one slot or several. (Very large
  contexts with several slots read prompts in smaller parts, and a different part size means reading them again.) It fixes a fault in every
  earlier version: if the model ended a raw completion (`/v1/completions`) by itself, another conversation came in
  between, and the first one's prompt and answer were then sent back exactly as they were, the first new token was chosen from
  the wrong place. Chats, a repeated prompt, "regenerate" and a retry were not affected. One case is left: a
  conversation that 0.9.0 or earlier set aside, continued and then stored, whose raw text is sent back ending exactly where it was set
  aside. It is right again once the conversation has been read anew.
- **0.9.0** changes no arithmetic, so **conversations stored by 0.8.0 are continued**. It also fixes a fault in how a
  restored conversation went on, in every version from 0.6.0 to 0.8.0: if it had ended inside a block of 4 tokens, and the
  server had been restarted (or the conversation had moved to a card that had not read that far), that one block got a
  wrong index key. The K/V rows and the recurrent state were right, and the effect was small, a few words of an answer
  at most in what was measured, but the answer was not always the one the conversation would have given without the
  restart. Now the rows, keys, state and logits are the same byte for byte (`engine/tests/test_restore.cu`), also checked
  with a conversation of 151K tokens. A key that an earlier version stored wrongly stays as it is until that
  conversation is read again.
- **0.8.0** changed the arithmetic of drafting windows of 9 to 16 tokens (see [[Numerics]]), so **conversations stored by
  0.7.0 are read again, not continued**; so are those stored with the default by a server started with
  `NEO_HC_TAIL_MAX=8 NEO_MVS_9=0`, and the other way round. Checked: 0.7.0's conversation read again by 0.8.0, 0.8.0's
  continued after a restart (21 new tokens read instead of 4,878).
- **0.7.0** changed the arithmetic of drafting windows (16-product fp16 partial sums, see [[Numerics]]), so
  **conversations stored by 0.6.2 are read again, not continued**. The same goes for a server started with
  `NEO_MVS_H16=0` and files stored with the default, and the other way round.
- A conversation stored by one model file (ISTA or Swift) is never continued by the other.

## What it costs

A full 768K conversation takes about **10 GB of system memory** besides the n-gram table, or about 52 GB together with the
table in memory. With 8 GB in all, keep to the 64K context. See [[Memory and the n-gram table]].

## How it stays exact

The K/V cache of older tokens lives in system memory; the card keeps the newest ones and those used recently. This moves
data and changes no arithmetic: logits and texts are **bit-identical** to a run that keeps everything on the card, checked
up to 94K tokens, and at 257K between two very different amounts on the card.

Conversations are matched by their longest common token prefix, so a conversation is continued from the last point it
shares with the new prompt. That is why a client that drops the earlier reasoning still continues cheaply.
