# Models

Since 1.0.0 every model file is loaded on its own, on the cards you choose, beside the others. They all answer at one address, and
apps choose by name.

| model | name for apps | size | what it is |
| --- | --- | ---: | --- |
| `ista` | `qwen4-35b-a3b-iq3_xxs` | 15.5 GB | the original, IQ3_XXS by ISTA-DASLab. The default |
| `swift` | `swift-qwen4-35b-a3b-iq3_xxs` | 15.5 GB | UkisAI's fine-tune that thinks for fewer tokens, IQ3_XXS |
| `iq2s` | `qwen4-35b-a3b-iq2_s` | 13.4 GB | the original in fewer bits: smaller on the card, less accurate |
| `q4` | `qwen4-35b-a3b-q4_k_xl` | 24.7 GB | the original in more bits, UD-Q4_K_XL by Unsloth: the most accurate, made for two cards |

`ista`, `swift` and `iq2s` share one 41 GB n-gram table (or the small one, [[Memory and the n-gram table]]). `q4` has its own, 11.5 GB.
Every model reads images with the same projector.

## Loading

On the [[Web page]]'s Monitor: **"Load a model"**, then the model, the cards, the context and how many conversations at once. In a terminal:

```bash
./neo models                      # which are here, which are loaded, their names
./neo get q4                      # finds it on this computer, or downloads it
./neo load ista 0                 # on card 0
./neo load q4 1+2                 # on cards 1 and 2, which work as one, beside it
./neo load ista 0,1               # a copy on each card
./neo load q4 0+1 --switch        # what is in the way is unloaded first
./neo load q4 --context 256K --slots 2
./neo unload ista 1               # only the copy on card 1; the others go on
./neo unload q4                   # all of it; without a name, every model
```

- **Without cards**, Neo takes free ones that fit: one, or for `q4` two if there are two.
- **What is loaded comes back** at the next start, unless `load_at_start` is `off`.
- **Nothing is unloaded without a word.** If another model is in the way, `./neo load` says which and stops; `--switch`, or Swap on the page, goes on.
- An answer in progress is always finished before a model or a copy goes.
- Each model runs in a process of its own. If one fails, the others go on, and it is started again if it had served.

## Two cards as one

`0+1` lets two cards work as one: each holds half of the model, and both work on every token. `0,1` is something else: a whole copy on each, for more
conversations at once ([[Several cards]]).

- Any model can run on two linked cards. `q4` is made for it, because one card cannot hold it.
- Everything works as on one card: up to four conversations, contexts to 1M, conversations that are set aside or stored, images.
- **The cards write into each other's memory, if the computer lets them.** Where it does not, they exchange everything through system memory, which is slower; the log then says "cannot write into each other's memory" (since 1.1.0; 1.0.0 loaded
  forever). The usual reason is the IOMMU, which many AMD boards have on. `sudo dmesg | grep IO_PAGE_FAULT` shows it. Add `iommu=pt` to the kernel's command line (Debian and Ubuntu: `GRUB_CMDLINE_LINUX_DEFAULT` in
  `/etc/default/grub`, then `sudo update-grub` and a restart), or switch the IOMMU off in the BIOS if you do not hand devices to virtual machines.
- Both cards need 16 GB. They do not need to sit next to each other, and one may be on a x8 slot.
- Answers can differ by a word from one card's, as they do between any two ways to order the same sums ([[Numerics]]).
- A model's cards are all single or all pairs.

One conversation, tokens per second (more: [[Performance]]):

| one conversation | fresh text | code / doc edits | reading 39K tokens | writing after it |
| --- | ---: | ---: | ---: | ---: |
| Q4_K_XL, two cards | 170.6 | 364 / 392 | 2,434 | 137.0 |
| IQ3_XXS, two cards | 174.5 | 351 / 382 | 2,341 | 137.7 |
| IQ2_S, two cards | 176.1 | 344 / 365 | 2,358 | 144.4 |
| IQ3_XXS, one card | 130.6 | 253 / 275 | 1,133 | 104.7 |
| IQ2_S, one card | 131.0 | 244 / 265 | 1,147 | 108.7 |
| Q4_K_XL, one card | 77.2 | 121 / 128 | 581 | 66.7 |

**`q4` on one 16 GB card** works too. A part of its experts then stays in 23 GB of system memory, and it writes at under half and reads at a quarter of the speed of two cards. A 12 GB card is too
small for it.

## Names and what apps see

`GET /v1/models` lists every model that is on this computer, the loaded ones first. Each entry has its own context, image input, tools and reasoning levels, its
`quantization`, and a `status`: `loaded`, `loading` or `unloaded`. So an app can be set up once for each of them.

- A request that names a loaded model goes to it.
- A model that is not loaded gives an error that says how to load it. It is never answered by another one.
- A name Neo does not know, or none, goes to the model that was loaded first. The old name `qwen4-35b-a3b` works that way.
- `./neo config q4.alias my-model` gives a model another name.

**Let requests load models:** `./neo config load_on_request last`. A request for a model that is not loaded then loads it, on free cards only. See
[[Everyday use]].

## Settings of one model

The general settings `context`, `slots` and `index_bits` count for every model that has none of its own:

```bash
./neo config context 128K         # for all
./neo config q4.context 256K      # for this one
./neo config q4.context default   # the general one again
```

The same goes for `slots`, `index_bits`, `cards`, `alias`, `model` and `ngram_file`; see [[Configuration]].

## Memory of the computer

- An n-gram table is in memory once, however many models use it. `q4`'s own comes on top.
- The memory for conversations that are set aside (`conversations_ram`) is shared by the loaded models, and so is the drive space (`conversations_disk`): it is one
  limit for all of them, and the conversations used longest ago go first.
- `q4` on one card takes 23 GB for its experts, and a 12 GB card 12.6 GB.
