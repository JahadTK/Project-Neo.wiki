# Configuration

All settings live in `neo.conf`, a small text file next to `./neo`. It is written by `./neo setup` and can be edited by
hand; `./neo restart` applies changes. `./neo config` shows the current values, and `./neo config NAME VALUE` changes one.
The [[Web page]]'s Advanced tab shows the same settings, each with an explanation, and can change them too.

> `neo.conf` can hold an API key. Do not share it.

## Settings

| name | default | what |
| --- | --- | --- |
| `variant` | `ista` | which model file: `ista` (the original) or `swift` (UkisAI's fine-tune that thinks for fewer tokens) or `iq2s` (1.0.0: the original in fewer bits, smaller on the card, less accurate). Same engine, same n-gram table. `./neo config variant swift` finds or downloads the other file |
| `model` | *(set by setup)* | the model file, split 1 of 2 |
| `ngram_file` | *(empty)* | the n-gram table's file, if it is not next to the model (or in `ngram/` there). It may be on another drive |
| `ngram` | `auto` | where the 41 GB n-gram table is read from: `ram`, `drive`, or `auto` (ram if it fits). Same answers either way; see [[Memory and the n-gram table]] |
| `ngram_table` | `full` | (1.0.0) which n-gram table: `full` (41 GB, as released) or `small` (21.8 GB, rounded to 8 bits); found or downloaded when changed; see [[Memory and the n-gram table]] |
| `images` | `off` | image input: `on` (PNG, JPEG and WebP in chat messages; the 0.9 GB image projector) or `off`. Text answers are the same either way; see [[Images]] |
| `projector_file` | *(empty)* | the image projector's file, if it is not next to the model |
| `gpus` | `0` | which cards, by the numbers `nvidia-smi` shows: one (`0`) or as many as the computer has (`0,1,2,...`). They share one port and one model; see [[Several cards]] |
| `conversations_days` | `0` | (1.0.0) delete conversations not used for so many days, in memory and on the drive; `0`: never. See [[Long conversations]] |
| `idle_unload` | `0` | (1.0.0) minutes without a request (1 to 10080) after which the model is taken off every card; `0`: never. See [[Everyday use]] |
| `load_on_request` | `off` | (1.0.0) when no card has the model: `off`, requests get an error; `first`, a request loads it on the first free P100; a card's number (or `0,1`), on that card. See [[Everyday use]] |
| `after_unload` | `wait` | (1.0.0) with `load_on_request` on, after an unload by hand: `wait`, requests load nothing until `./neo load`; `load`, the next request loads it again |
| `load_at_start` | `on` | (0.11.0) `on`: the model is loaded when the server starts. `off`: the server starts with nothing on the cards and waits for `./neo load` or the web page; see [[Everyday use]] |
| `context` | `65536` | context in tokens: 64K, 128K, 256K, 512K, 768K or 1M, or any size in K up to 1M, for example `467K`. What does not fit on the card stays in memory; see [[Long conversations]] |
| `slots` | `1` | conversations at once on each card: `1` (the others wait their turn) to `4`. Each has the whole context; what does not fit is refused. See [[Several conversations]] |
| `index_bits` | `auto` | (1.0.0) how precisely the index of each conversation is kept on the card: `32`, `16` or `8` bits a number, or `auto`: 16, or 8 where 16 do not fit. It raises or lowers the longest context; see [[Several conversations]] |
| `balance` | `balanced` | with several slots, when one reads a prompt while others write, who goes first: `writing`, `balanced` or `reading` |
| `prompt_order` | `shortest` | with several slots, when several prompts wait to be read: `shortest` (the least left first), `turns` (a part of each in turn) or `order` (one after the other) |
| `conversations_ram` | `auto` | memory for conversations that are set aside, in GB: `auto`, `0` (off) or a number |
| `conversations_disk` | `0` | drive space for those that no longer fit, in GB. `0` is off. The files hold their text |
| `conversations_folder` | *(empty)* | where those files go (default `.neo/conversations`) |
| `responses_mb` | `64` | memory for responses kept for `previous_response_id` ([Responses API](API#stored-responses)), in MB, the oldest given up first; never on the drive. `0`: none are kept |
| `port` | `8094` | the port the server listens on |
| `host` | `127.0.0.1` | `127.0.0.1`: only this computer. `0.0.0.0`: the whole network (an `api_key` is advised) |
| `api_key` | *(empty)* | clients must send it as `Authorization: Bearer KEY`. Empty: no key |
| `reasoning` | `xhigh` | default reasoning effort: `off`, `low`, `high` or `xhigh`. A request can choose its own. On the Messages API it applies only to requests that ask for thinking ([since 0.10.0](API#reasoning-in-the-messages-api)) |
| `extra_args` | *(empty)* | more options for `server/neo_server.py` (see its `--help`) |

### Engine options (0.6.0)

Drafting, the loop guard, prompt reading, images and the server. On the web page they are under "More engine options".

| name | default | what |
| --- | --- | --- |
| `draft_mtp` | `on` | drafting with the model's own MTP head: `on` or `off`. Only the speed changes |
| `draft_lookup` | `on` | drafting by n-gram lookup, from earlier text of the same conversation (not from the 41 GB n-gram table): `on` or `off`. Only the speed changes |
| `loop_guard` | `nudge` | when the model starts repeating itself: `off`, `report`, `nudge`, `end_reasoning` or `stop`; see [[Loop guard]] |
| `loop_escalate` | `8192` | with `nudge`: tokens a loop may go on after the nudge before the reasoning is ended; `0`: never |
| `batch` | `auto` | prompt tokens read per step: `auto`, `2048`, `1024` or `512`. Smaller leaves more VRAM for context, and reads more slowly |
| `alias` | `qwen4-35b-a3b` | the model name the API reports |
| `stop_grace` | `8` | seconds a running answer gets to finish when the server stops; after that it is cut off and its client is told |
| `ngram_warm` | `on` | with the n-gram table in memory: load it in the background at start (`on`), or as it is needed (`off`) |
| `image_fetch` | `off` | images given as http(s) addresses: `on` fetches them, `off` accepts only images sent with the request |
| `image_max_mb` | `20` | the largest image file accepted, in MB (1 to 200) |
| `image_cache_mb` | `256` | memory for recently read images, in MB, so a repeated image is not read again |
| `image_max_tokens` | `480` | the most tokens one image becomes (64 to 768); larger images are scaled down. Fewer reads faster, more keeps detail |
| `image_encoder` | `card` | (0.11.1) where images are encoded: `card`, the one that reads the prompt (about 0.6 s a photo, no VRAM), or `processor`; see [[Images]] |
| `image_threads` | `auto` | processor threads for images: `auto` (one per core) or a number; with `image_encoder` = `card` they only decode and resize |

### Which apply without a restart

On the web page these apply at once: `reasoning`, `api_key`, `alias`, `loop_guard`, `loop_escalate`, `image_fetch`,
`image_max_mb`, `balance`, `prompt_order` and `responses_mb`, and `gpus` (the Cards setting: a card is added or taken off while the others
keep serving). `idle_unload`, `load_on_request`, `after_unload` and `conversations_days` apply at once. `load_at_start` is saved at once and read at the next start. Every other setting waits for "Apply and restart". Changed with `./neo config` or in the file, every setting waits for
`./neo restart`. See [[Web page]] for what the page
asks before it restarts.

Since 0.11.0 a restart first checks that the new settings can start. If they cannot, the running server stays up and the reason
is shown. `./neo restart --check` only checks.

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

### `slots`

1 by default: one request at a time on each card. With 2 to 4, a card serves that many side by side, each with the whole
context. Of the sizes setup offers, 2 and 3 slots go up to 256K and 4 up to 128K; `./neo config` says what fits when something does not.
What it gains, and when it does not: [[Several conversations]].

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

### The names since 0.8.0

Until 0.7.0 the switches and two of the files carried the project's early name. 0.8.0 renamed them:

| before 0.8.0 | since 0.8.0 |
| --- | --- |
| every `SOLO_X` switch (`SOLO_NGRAM`, `SOLO_PARK_GB`, `SOLO_CALIBRATE`, ...) | `NEO_X`, the rest of the name the same (`NEO_NGRAM`, `NEO_PARK_GB`, `NEO_CALIBRATE`, ...) |
| `engine/build/libsolo_api.so` | `engine/build/libneo.so` |
| `engine/build/solo_cli` | `engine/build/neo_cli` |
| `server/solo_server.py` | `server/neo_server.py` |
| log lines starting `solo:` | `neo:` |
| `owned_by: "solo-p100"` in `/v1/models` | `"project-neo"` |

**The old names are gone in 0.10.0.** They still worked in 0.8 and 0.9. If you set such a switch yourself, in a shell profile, a script
or a service file, rename it: `SOLO_X` becomes `NEO_X`, and the value stays the same. One that is still set has no effect, and
the server's log has a line for each: `neo: SOLO_PARK_GB is set but not read any more; its name is NEO_PARK_GB`
(`./neo logs`). The settings in `neo.conf` never had the old names, so nothing changes there.

0.10.0 also renames the functions of the engine library: `solo_open`, `solo_prefill` and the others are now `neo_open`,
`neo_prefill` and so on. Only a program of your own that loads `libneo.so` itself has to change.

Bench scripts in `bench/` set the new names; to compare with a tree before 0.8.0, which reads only `SOLO_*`, set the old
names for it.

| switch | default | what |
| --- | --- | --- |
| `NEO_BATCH` | unset | prompt tokens per forward call, same as `--batch`; unset chooses 2048, 1024 or 512 (see [[Memory and the n-gram table]]) |
| `NEO_LOOP_GUARD` | `nudge` | server default for the loop guard; see [[Loop guard]] |
| `NEO_LOOP_ESCALATE` | `8192` | with `nudge`: end the reasoning if a loop goes on this many tokens after detection (0: never) |
| `NEO_DRAFT_SET` | `engine/data/draft_set_qwen4.txt` | the MTP draft vocabulary: the 64K tokens the model generates most (`bench/draft_corpus.py`, `bench/draft_set.py`); empty means token ids 0..65535 |
| `NEO_NGRAM` | `ram` | `ssd`: the n-gram table stays on the drive and its rows are read as needed; `./neo` sets it from `ngram` |
| `NEO_NGRAM_WARM` | `1` | with `NEO_NGRAM=ram`: page the table and token embedding into the page cache in the background at load; `./neo` sets it from `ngram_warm` |
| `NEO_DRAFT_MATCH` | `10` | (0.10.2) a guess from earlier text of the conversation is drafted only from this many matching tokens on; `3` is 0.10.1's |
| `NEO_DRAFT_ODDS` | `1` | (0.10.2) an MTP draft goes into the window only while its chance of being accepted pays for it; `0` is 0.10.1's gate. `NEO_DRAFT_ODDS=0 NEO_DRAFT_MATCH=3` gives 0.10.1's drafting |
| `NEO_MTP_MAX` | `5` | the most MTP drafts in a row (5 at most; 3 with `NEO_DRAFT_ODDS=0`) |
| `NEO_CALIBRATE` | `1` | measure draft costs at load; `0` uses fixed costs, for repeatable drafting in A/B tests of outputs |
| `NEO_GEMM_H2` | `1` | half2 prompt GEMM (see [[Numerics]]); `0` restores the fp32 GEMM |
| `NEO_GEMM_N` | `1` | the k_gemmN family of prompt GEMMs; `0` restores the earlier half2 kernel |
| `NEO_HALF2` | `1` | half2 for verify windows of 2-16 tokens; `0` restores fp32 |
| `NEO_LS_MVS` | `1` | (0.7.0) verify windows of 2-16 tokens on the lane-sliced matrices: activations staged in shared memory, 16 columns in one pass. The same results as `0`, the earlier kernels in parts of 8 |
| `NEO_MVS_H16` | `1` | (0.7.0) with `NEO_LS_MVS`: fp16 partial sums of 16 products (two 8-value groups) before the fp32 conversion; `0` restores 8, the 0.6.2 numbers bit for bit. See below |
| `NEO_MVS_R` | `0` | (0.7.0) with `NEO_LS_MVS`: force 1, 2 or 4 matrix rows per warp (4 only up to 8 columns), for tests; `0` chooses by column count and matrix height |
| `NEO_HC_TAIL_MAX` | `16` | (0.8.0) drafting windows of up to this many tokens run the hc chain in the persistent fp32 kernel; `8` is 0.7.0's limit (windows of 9-16 then took the three-launch path). See [[Numerics]] |
| `NEO_MVS_9` | `1` | (0.8.0) windows of 9 tokens in one 9-column pass on the lane-sliced matrices (half2 for all 9, like 10-16); `0` is 0.7.0's 8 columns plus the 9th on the single-column fp32 kernel. **`NEO_HC_TAIL_MAX=8 NEO_MVS_9=0` together give 0.7.0's decode arithmetic bit for bit** |
| `NEO_COMBINE4`, `NEO_ATTN_PF`, `NEO_ROW1`, `NEO_UP_EV`, `NEO_MTP_ROWS` | `1` | (0.8.0) prompt-path changes that give the same bits: the expert combine with four values per thread, the next K/V tile of sparse prompt attention requested before the current one is used, one-row F32 matrices without the tiled GEMM, rows gathered while the MTP catch-up runs and reused by it; `0` turns each off |
| `NEO_GN_C` | `1` | (0.9.0) the prompt GEMM `k_gemmC` for the lane-sliced dense matrices (Q4_K, Q5_K, Q6_K, IQ4_XS), from 256 tokens a chunk on; `0` goes back to 0.8.0's `k_gemmL`. Same bits |
| `NEO_GN_CQ` | `1` | (0.9.0) the same for the Q8_0 matrices (hc mixers, shared expert) |
| `NEO_GN_CE` | `1` | (0.9.0) the same for the expert matrices, in tiles of 64 tokens, from 768 tokens a chunk on |
| `NEO_XH_REUSE` | `1` | (0.9.0) the fp16 form of a prompt GEMM's activations is made once and used again by the next matrix that reads the same ones (the experts' gate and up, the shared expert's gate and up); `0` makes it for every matrix. Same bits |
| `NEO_HC_NORM_PREP` | `1` | (0.9.0, with `NEO_XH_REUSE`) the hc post-norm of a prompt writes that fp16 form in the same pass. Same bits |
| `NEO_ATTN_C` | `1` | (0.9.0) sparse prompt attention in `k_qsa_attend_c`; `0` goes back to 0.8.0's kernel (`NEO_ATTN_S`, `NEO_ATTN_PF`). Same bits |
| `NEO_GDN_CONV8`, `NEO_GDN_AHEAD` | `1` | (0.9.0) the prompt GDN's convolution takes 8 tokens' inputs at once, and its delta rule loads the next token's inputs while it works on the current one; `0` turns each off. Same bits |
| `NEO_ARITH_PROBE` | `1` | (0.8.0) the arithmetic probe at load, about 1 s per card (see [[Long conversations]]); `0` skips it, and then no stored conversation is continued |
| `NEO_ATTN_S`, `NEO_GDN2` | `1` | sparse prompt attention and the two-kernel prompt GDN; `0` restores the older kernels |
| `NEO_GN_L`, `NEO_GN_D64`, `NEO_GN_D128`, `NEO_GN_Q128`, `NEO_GN_KSD`, `NEO_D2L` | `1` | newer prompt GEMM kernels, tile sizes and weight layouts; `0` turns each off |
| `NEO_ETINY` | `8` | a separate GEMM for expert tiles of at most this many tokens; `0` turns it off |
| `NEO_ATTN_CELLS` | `80` | selected cells per block in the decode attention (see [[Numerics]]); `0` splits the work by position, as before |
| `NEO_IDX_T`, `NEO_GDN4`, `NEO_HC_TAIL`, `NEO_MTP_KV` | `1` | the newer indexer, decode GDN, decode hc chain and MTP catch-up; `0` restores the older ones |
| `NEO_SLOTS`, `NEO_BALANCE`, `NEO_PROMPT_ORDER` | `1`, `balanced`, `shortest` | (0.10.0) the settings `slots`, `balance` and `prompt_order` for a server started by hand (`--slots`, `--balance`, `--prompt-order`); `./neo` gives the options |
| `NEO_SLOT_JOIN` | `1` | (0.10.0) with several slots: conversations that write share the steps of the model; `0`: each step serves one of them. Same results |
| `NEO_GPUS` | unset | the cards for `server/run_unity.sh` when `--gpus` is not given; `./neo` sets it |
| `NEO_POOL_DEBUG` | unset | `1` logs every routing decision and handover to the server log |
| `NEO_VISION_MAX_TOKENS` | `480` | the most tokens one image becomes; `./neo` sets it from `image_max_tokens` (see [[Images]]) |
| `NEO_VISION_MAX_PIXELS` | `50000000` | the largest image accepted, in pixels |
| `NEO_VIS_THREADS` | physical cores | threads of the image encoder; `./neo` sets it from `image_threads` when that is not `auto` |
| `NEO_VIS_ISA` | unset | `avx2` or `scalar`: a lower instruction set for the image encoder than the CPU has, for comparisons |
| `NEO_VIS_PROF` | unset | `1`: the image encoder's time per part (matmuls, attention, the rest) in the server log |

`engine/build/neo_cli` runs the engine without the server (prompt logits, greedy generation, timing, perplexity).

### `NEO_MVS_H16`

0.7.0's faster decode comes from the drafting windows' new kernel (`NEO_LS_MVS`) and its 16-product fp16 partial sums
(`NEO_MVS_H16`). The partial sums are a numeric change, taken after quality gates: full-text perplexity on Vim's
`version9.txt` is 3.3832 one token at a time, 3.3797 in 4-token drafting windows with H16, and 3.3825 with
`NEO_MVS_H16=0` (ggml-cuda source: 2.2020, 2.1993, 2.2007); needles 3/3. `NEO_MVS_H16=0` gives 0.6.2's arithmetic bit for
bit. Like every `NEO_*` switch that changes results, it is part of the fingerprint
of stored conversations: a server started with it does not continue conversations stored without it, and the other way
round (see [[Long conversations]]). Details: [[Numerics]].
