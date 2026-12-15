# Configuration

All settings live in `neo.conf`, a small text file next to `./neo`. It is written by `./neo setup` and can be edited by
hand; `./neo restart` applies changes. `./neo config` shows the current values, and `./neo config NAME VALUE` changes one.
The [[Web page]]'s Advanced tab shows the same settings, each with an explanation, and can change them too.

> `neo.conf` can hold an API key. Do not share it.

## Settings

| name | default | what |
| --- | --- | --- |
| `variant` | `ista` | which model file: `ista` (the original) or `swift` (UkisAI's fine-tune that thinks for fewer tokens). Same engine, same n-gram table. `./neo config variant swift` finds or downloads the other file |
| `model` | *(set by setup)* | the model file, split 1 of 2 |
| `ngram_file` | *(empty)* | the n-gram table's file, if it is not next to the model (or in `ngram/` there). It may be on another drive |
| `ngram` | `auto` | where the 41 GB n-gram table is read from: `ram`, `drive`, or `auto` (ram if it fits). Same answers either way; see [[Memory and the n-gram table]] |
| `images` | `off` | image input: `on` (PNG, JPEG and WebP in chat messages; the 0.9 GB image projector, about 2 GB of memory) or `off`. Text answers are the same either way; see [[Images]] |
| `projector_file` | *(empty)* | the image projector's file, if it is not next to the model |
| `gpus` | `0` | which cards, by the numbers `nvidia-smi` shows: one (`0`) or as many as the computer has (`0,1,2,...`). They share one port and one model; see [[Several cards]] |
| `context` | `65536` | context in tokens: 64K, 128K, 256K, 512K or 768K. What does not fit on the card stays in memory; see [[Long conversations]] |
| `conversations_ram` | `auto` | memory for conversations that are set aside, in GB: `auto`, `0` (off) or a number |
| `conversations_disk` | `0` | drive space for those that no longer fit, in GB. `0` is off. The files hold their text |
| `conversations_folder` | *(empty)* | where those files go (default `.neo/conversations`) |
| `port` | `8094` | the port the server listens on |
| `host` | `127.0.0.1` | `127.0.0.1`: only this computer. `0.0.0.0`: the whole network (an `api_key` is advised) |
| `api_key` | *(empty)* | clients must send it as `Authorization: Bearer KEY`. Empty: no key |
| `reasoning` | `xhigh` | default reasoning effort: `off`, `low`, `high` or `xhigh`. A request can choose its own |
| `extra_args` | *(empty)* | more options for `server/solo_server.py` (see its `--help`) |

### Engine options (0.6.0)

Drafting, the loop guard, prompt reading, images and the server. On the web page they are under "More engine options".

| name | default | what |
| --- | --- | --- |
| `draft_mtp` | `on` | drafting with the model's own MTP head: `on` or `off`. Only the speed changes |
| `draft_lookup` | `on` | drafting from the n-gram table: `on` or `off`. Only the speed changes |
| `loop_guard` | `nudge` | when the model starts repeating itself: `off`, `report`, `nudge`, `end_reasoning` or `stop`; see [[Loop guard]] |
| `loop_escalate` | `8192` | with `nudge`: tokens a loop may go on after the nudge before the reasoning is ended; `0`: never |
| `batch` | `auto` | prompt tokens read per step: `auto`, `2048`, `1024` or `512`. Smaller leaves more VRAM for context, and reads more slowly |
| `alias` | `qwen4-35b-a3b` | the model name the API reports |
| `stop_grace` | `8` | seconds a running answer gets to finish when the server stops |
| `ngram_warm` | `on` | with the n-gram table in memory: load it in the background at start (`on`), or as it is needed (`off`) |
| `image_fetch` | `off` | images given as http(s) addresses: `on` fetches them, `off` accepts only images sent with the request |
| `image_max_mb` | `20` | the largest image file accepted, in MB (1 to 200) |
| `image_cache_mb` | `256` | memory for recently read images, in MB, so a repeated image is not read again |
| `image_max_tokens` | `480` | the most tokens one image becomes (64 to 768); larger images are scaled down. Fewer reads faster, more keeps detail |
| `image_threads` | `auto` | processor threads for reading images: `auto` (one per core) or a number |

### Which apply without a restart

On the web page these apply at once: `reasoning`, `api_key`, `alias`, `loop_guard`, `loop_escalate`, `image_fetch` and
`image_max_mb`, and since 0.6.1 `gpus` (the Cards setting: a card is added or taken off while the others keep serving). Every other setting waits for "Apply and restart", or `./neo restart`. See [[Web page]] for what the page
asks before it restarts.

## Notes on the ones that matter

### `gpus`

A list, not a single number. `0` is one card; `0,1,2` is three, sharing one port. Each card keeps a complete copy of the
model, so a request runs at full single-card speed and the cards add up. There is no limit in the server; use as many as
the computer has. The numbers are those `nvidia-smi` shows, also inside the server: `1,2` stays cards 1 and 2.

Since 0.6.1 the web page adds and takes off cards while the server runs, and `gpus` follows; `./neo config gpus` still
needs `./neo restart`. See [[Several cards]].

### `context`

64K by default. Larger contexts cost system memory, not card memory: the newest part of the conversation stays on the card
and older parts are read from the computer's memory as they are needed. A full 768K conversation takes about 10 GB of
memory besides the n-gram table. See [[Long conversations]].

### `ngram`

`auto` decides at each start: `ram` if the table fits with room to spare (about 46 GB free), else `drive`. Each start says
which it chose and why. The answers are the same either way. See [[Memory and the n-gram table]].

### `host` and `api_key`

By default the server listens on this computer only. Opened to the network, an API key is advised. Since 0.6.0 a server
open to the network without a key is **allowed, with a warning**, instead of refused: `./neo start`, `./neo status` and the
web page say that anyone on the network can use it. Setup offers it directly (`-` at its API key question) and keeps that
choice when it is run again. With a key set, the
web page asks for it too. The connection is not encrypted: use it in networks you trust, or behind a proxy with TLS.

### `images`

`./neo config images on` finds or downloads the image projector (0.9 GB, after asking); off, nothing of the image encoder
loads. See [[Images]].

## Environment switches

These are for tests and comparisons; normal use needs none of them. They are read by the engine and the server, not by
`./neo`.

| switch | default | what |
| --- | --- | --- |
| `SOLO_BATCH` | unset | prompt tokens per forward call, same as `--batch`; unset chooses 2048, 1024 or 512 (see [[Memory and the n-gram table]]) |
| `SOLO_LOOP_GUARD` | `nudge` | server default for the loop guard; see [[Loop guard]] |
| `SOLO_LOOP_ESCALATE` | `8192` | with `nudge`: end the reasoning if a loop goes on this many tokens after detection (0: never) |
| `SOLO_DRAFT_SET` | `engine/data/draft_set_qwen4.txt` | the MTP draft vocabulary: the 64K tokens the model generates most (`bench/draft_corpus.py`, `bench/draft_set.py`); empty means token ids 0..65535 |
| `SOLO_NGRAM` | `ram` | `ssd`: the n-gram table stays on the drive and its rows are read as needed; `./neo` sets it from `ngram` |
| `SOLO_NGRAM_WARM` | `1` | with `SOLO_NGRAM=ram`: page the table and token embedding into the page cache in the background at load; `./neo` sets it from `ngram_warm` |
| `SOLO_CALIBRATE` | `1` | measure draft costs at load; `0` uses fixed costs, for repeatable drafting in A/B tests of outputs |
| `SOLO_GEMM_H2` | `1` | half2 prompt GEMM (see [[Numerics]]); `0` restores the fp32 GEMM |
| `SOLO_GEMM_N` | `1` | the k_gemmN family of prompt GEMMs; `0` restores the earlier half2 kernel |
| `SOLO_HALF2` | `1` | half2 for verify windows of 2-16 tokens; `0` restores fp32 |
| `SOLO_LS_MVS` | `1` | (0.7.0) verify windows of 2-16 tokens on the lane-sliced matrices: activations staged in shared memory, 16 columns in one pass. The same results as `0`, the earlier kernels in parts of 8 |
| `SOLO_MVS_H16` | `1` | (0.7.0) with `SOLO_LS_MVS`: fp16 partial sums of 16 products (two 8-value groups) before the fp32 conversion; `0` restores 8, the 0.6.2 numbers bit for bit. See below |
| `SOLO_MVS_R` | `0` | (0.7.0) with `SOLO_LS_MVS`: force 1, 2 or 4 matrix rows per warp (4 only up to 8 columns), for tests; `0` chooses by column count and matrix height |
| `SOLO_ATTN_S`, `SOLO_GDN2` | `1` | sparse prompt attention and the two-kernel prompt GDN; `0` restores the older kernels |
| `SOLO_GN_L`, `SOLO_GN_D64`, `SOLO_GN_D128`, `SOLO_GN_Q128`, `SOLO_GN_KSD`, `SOLO_D2L` | `1` | newer prompt GEMM kernels, tile sizes and weight layouts; `0` turns each off |
| `SOLO_ETINY` | `8` | a separate GEMM for expert tiles of at most this many tokens; `0` turns it off |
| `SOLO_ATTN_CELLS` | `80` | selected cells per block in the decode attention (see [[Numerics]]); `0` splits the work by position, as before |
| `SOLO_IDX_T`, `SOLO_GDN4`, `SOLO_HC_TAIL`, `SOLO_MTP_KV` | `1` | the newer indexer, decode GDN, decode hc chain and MTP catch-up; `0` restores the older ones |
| `NEO_GPUS` | unset | the cards for `server/run_unity.sh` when `--gpus` is not given; `./neo` sets it |
| `NEO_POOL_DEBUG` | unset | `1` logs every routing decision and handover to the server log |
| `SOLO_VISION_MAX_TOKENS` | `480` | the most tokens one image becomes; `./neo` sets it from `image_max_tokens` (see [[Images]]) |
| `SOLO_VISION_MAX_PIXELS` | `50000000` | the largest image accepted, in pixels |
| `SOLO_VIS_THREADS` | physical cores | threads of the image encoder; `./neo` sets it from `image_threads` when that is not `auto` |
| `SOLO_VIS_ISA` | unset | `avx2` or `scalar`: a lower instruction set for the image encoder than the CPU has, for comparisons |
| `SOLO_VIS_PROF` | unset | `1`: the image encoder's time per part (matmuls, attention, the rest) in the server log |

`engine/build/solo_cli` runs the engine without the server (prompt logits, greedy generation, timing, perplexity).

### `SOLO_MVS_H16`

0.7.0's faster decode comes from the drafting windows' new kernel (`SOLO_LS_MVS`) and its 16-product fp16 partial sums
(`SOLO_MVS_H16`). The partial sums are a numeric change, taken after quality gates: full-text perplexity on Vim's
`version9.txt` is 3.3832 one token at a time, 3.3797 in 4-token drafting windows with H16, and 3.3825 with
`SOLO_MVS_H16=0` (ggml-cuda source: 2.2020, 2.1993, 2.2007); needles 3/3. `SOLO_MVS_H16=0` gives 0.6.2's arithmetic bit for
bit. Like every `SOLO_*` switch that changes results, it is part of the fingerprint
of stored conversations: a server started with it does not continue conversations stored without it, and the other way
round (see [[Long conversations]]). Details: [[Numerics]].
