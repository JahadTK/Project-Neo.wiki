# Memory and the n-gram table

The model's 41 GB n-gram table **never goes to the card**. `ngram` in the settings says where it is read from:

- `auto` (default): `ram` if it fits with room to spare (about 46 GB free), else `drive`. Each start says which and why.
- `ram`: the whole table is kept in memory.
- `drive`: only the rows in use are read from the drive, about 4 KB each.

**The answers are the same either way.** Change it with `./neo config ngram drive`, or in setup with `--ngram-in drive`.

## What it costs

Measured with a limit on the server's memory, the model files on a SATA SSD (Crucial MX500) and not in memory beforehand,
tokens per second:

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
at a time):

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
conversation**: the running one and those set aside. So a full 768K conversation takes about 10 GB, or about 52 GB together
with the table in memory.

## Several cards

The table is **shared by every card and counted once**. Each card still needs its own 16 GB of VRAM for its copy of the
model. See [[Several cards]].

## The token embedding

The model's token embedding (BF16, 1 GB) also stays in system memory, memory-mapped and shared by every card.
