# Memory and the n-gram table

The model's 41 GB n-gram table **never goes to the card**. `ngram` in the settings says where it is read from:

- `auto` (default): `ram` if it fits with room to spare (about 46 GB free), else `drive`. Each start says which and why.
- `ram`: the whole table is kept in memory.
- `drive`: only the rows in use are read from the drive, about 4 KB each.

**The answers are the same either way.** Change it with `./neo config ngram drive`, or in setup with `--ngram-in drive`.

## What it costs

Measured with a limit on the server's memory, the model files on a SATA SSD (Crucial MX500) and not in memory beforehand,
for 0.3.0. Tokens per second, unless a row says seconds. Later versions read and write faster; the comparison was not repeated:

| | table in memory | from the SSD, limit 8 or 16 GB |
| --- | ---: | ---: |
| reading a 36.6K-token prompt | 933 | 830 |
| time until its answer starts | 39 s | 44 s |
| writing, fresh text, three prompts | 96, 104, 126 | 91, 97, 119 |
| loading the model | 15 s (files already in memory) | 45 - 47 s |

8 and 16 GB gave the same figures. The server also ran at the same speed with limits of 4 and 3 GB; the system needs its
own memory on top, so **8 GB is a sensible minimum** for the computer. Larger computers that cannot hold the table (32 or
48 GB) were not measured separately. Forcing `ram` where the table does not fit is the slowest choice: 270 tokens per
second for the same prompt at 16 GB.

With the context set to 768K and the files on an NVMe SSD (12,000 random 4 KB reads per second one at a time, 208,000 at 32
at a time), the same tests as [[Performance]]'s comparison with llama.cpp, in tokens per
second (measured with 0.4.0):

| | table in memory | from the SSD, limit 8 GB |
| --- | ---: | ---: |
| reading a 38.8K-token prompt | 930 | 878 |
| writing, fresh text | 102.9 | 99.2 |
| writing after the long read | 87.0 | 84.9 |

## Why a hard disk is not suitable

That prompt took about 174,000 small reads from the SSD, and each written token takes about 20 until its rows have been used
before. A hard disk manages one or two hundred such reads per second, so it would need many minutes for a prompt like this
one. A hard disk is only usable when the table fits into memory.

## What the server itself takes

Next to the n-gram table: about **1 GB** (1.5 GB with the table on the drive), plus about **1.2 GB for every 100K tokens of
conversation**: the running ones and those set aside. So a full 768K conversation takes about 10 GB, or about 52 GB together
with the table in memory.

## Several cards

The table is **shared by every card and counted once**. Each card still needs its own 16 GB of VRAM for its copy of the
model. See [[Several cards]].

## The token embedding

The model's token embedding (BF16, 1 GB) also stays in system memory, memory-mapped and shared by every card.

## VRAM and context size

The default is a 64K context (65,536 tokens), with prompts read 2,048 tokens at a time (the batch). All GPU memory is
reserved while the server starts, before it reports ready (`neo: ready: all VRAM reserved, ...` in its log). Nothing
more is allocated after that, so a running server cannot run out of VRAM. On a P100 with nothing else on the card, 425 MiB
stay free at 64K and about 160 MiB at 768K.

- **The K/V cache** of older tokens (about 12 KB a token) lives in system memory; the card keeps the newest ones and those
  used recently, in whatever space the context's index leaves: about 100K tokens while a 768K context is nearly empty,
  about 9K when it is full. This moves data and changes no arithmetic: logits and texts are bit-identical to a run that
  keeps everything on the card, checked up to 94K tokens, and at 257K between two very different amounts on the card.
- **The batch** is chosen at startup: 2,048 if it fits, else 1,024, else 512, with a line in the log saying why. Prompts
  read about 6% slower at 1,024 and about 27% slower at 512 (0.9.0, a 15K-token prompt); writing speed is about the same.
- **With several slots** ([[Several conversations]]) each slot has a whole context, so the card keeps fewer tokens of each, and the batch may be
  smaller: 2,048 with four slots at 64K, 1,024 with four at 128K.
- **`--batch N` or `NEO_BATCH=N`** (the `batch` setting) is taken as given. If it does not fit, the server stops with a
  message that names a batch or a context that would.
- **At the context limit:** a prompt that is too long gets HTTP 400 (`context_length_exceeded`), also for streamed
  requests. An answer that reaches the end of the context stops with `finish_reason: "length"`. The last 20 positions are
  kept free for draft windows.
