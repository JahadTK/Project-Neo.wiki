# 12 GB cards

Since 1.0.0.

The 12 GB Tesla P100 cannot hold the whole model. Project Neo keeps as many experts of each layer on it as fit, the ones used last,
and all of them in system memory. When a token needs one that is not on the card, the card reads it from there. While a prompt is read,
the missing experts are copied next to the computing of the others, so that costs little. The answers are the same, to the last bit.

**What it needs.** 12.6 GB of system memory that stay reserved while the model is loaded, once for all cards. With the n-gram table in memory that
makes about 59 GB free, or 40 GB with the small table (`./neo config ngram_table small`). With less, the table is read from the drive.

**Contexts.** 1M with one to three conversations at once, 760K with four (index_bits auto). At 32 bits: 1M, 864K, 536K and 388K. The longer the context
and the more conversations, the fewer experts stay on the card (184 of 256 a layer with one conversation of 128K, 138 at the least).

**Speeds.** Measured on a 16 GB card held to the size of the 12 GB one:

| Tokens per second | 16 GB card | held to 12 GB | the same, link as slow as PCIe 3.0 x8 |
| --- | ---: | ---: | ---: |
| writing, one conversation | 116 | 109 | 105 |
| writing, another topic with every answer | 117 | 104 | 96 |
| writing, two conversations at once | 131 | 115 | - |
| writing, four conversations at once | 136 | 115 | 105 |
| reading 16K tokens | 1,086 | 1,088 | 1,091 |
| reading 48K tokens | 1,082 | 1,082 | 1,083 |
| writing after 48K tokens | 94 | 83 | 78 |
| writing after 100K tokens | 92 | 82 | 82 |

**What we could not measure.** The real card has three of the four memory stacks, 549 instead of 732 GB/s. Work that waits for the card's
memory gets slower by up to a quarter, writing most of all. `p100_check` ([below](#measuring-your-card)) shows it without a model, and `./neo bench` with one: results
from owners are welcome.

**Which computer.** The link matters, the memory hardly. The missing experts take a few GB/s; what the computer's memory gives beyond that is not used. We left the engine only a part of our
memory's 55 GB/s by loading the rest with other work:

| Computer | memory left | link | writing | reading 48K | writing after 48K |
| --- | ---: | --- | ---: | ---: | ---: |
| quad-channel DDR4 (X99, Xeon E5 v3/v4), dual DDR4-3200 | 55 GB/s | x16 | 107 | 1,086 | 83 |
| the same | 55 GB/s | x8 | 105 | 1,083 | 78 |
| dual-channel DDR4-2133/2400 | 28 GB/s | x16 | 107 | 1,063 | 86 |
| dual-channel DDR3-1333/1600 (Haswell, Broadwell) | 17 GB/s | x16 | 108 | 1,085 | 85 |
| the same | 17 GB/s | x8 | 105 | 1,072 | 78 |

(The DDR4-2133 row is from an earlier build.) All of them are worth it; a 12 GB card on an x4 link was not tried. The load we used does not limit what the card itself reads, so an old
computer may do a little worse than its row. Older processors are also slower at drafting, which this does not show. `p100_check` prints a computer's
memory speed, latency and link, to find its row.

**Together with 16 GB cards.** Both kinds can serve one port. All cards take the same prompt step, the 12 GB card's.

## Measuring your card

`p100_check` is built with the engine (`engine/build/p100_check`; see [[Building from source]]). It needs no model and takes about a minute. It prints
the memory a program gets, the speed of the card's memory, of the computer's memory and of the link, and how fast the expert kernels run. It
writes and sends nothing, and its output names only the card, the driver and these figures. With a model, use `./neo bench`.
