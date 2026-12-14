# Configuration

All settings live in `neo.conf`, a small text file next to `./neo`. It is written by `./neo setup` and can be edited by
hand; `./neo restart` applies changes. `./neo config` shows the current values, and `./neo config NAME VALUE` changes one.

> `neo.conf` can hold an API key. Do not share it.

## Settings

| name | default | what |
| --- | --- | --- |
| `variant` | `ista` | which model file: `ista` (the original) or `swift` (UkisAI's fine-tune that thinks for fewer tokens). Same engine, same n-gram table. `./neo config variant swift` finds or downloads the other file |
| `model` | *(set by setup)* | the model file, split 1 of 2 |
| `ngram_file` | *(empty)* | the n-gram table's file, if it is not next to the model (or in `ngram/` there). It may be on another drive |
| `ngram` | `auto` | where the 41 GB n-gram table is read from: `ram`, `drive`, or `auto` (ram if it fits). Same answers either way; see [[Memory and the n-gram table]] |
| `gpus` | `0` | which cards, by the numbers `nvidia-smi` shows: one (`0`) or as many as the computer has (`0,1,2,...`). They share one port and one model; see [[Several cards]] |
| `context` | `65536` | context in tokens: 64K, 128K, 256K, 512K or 768K. What does not fit on the card stays in memory; see [[Long conversations]] |
| `conversations_ram` | `auto` | memory for conversations that are set aside, in GB: `auto`, `0` (off) or a number |
| `conversations_disk` | `0` | drive space for those that no longer fit, in GB. `0` is off. The files hold their text |
| `conversations_folder` | *(empty)* | where those files go (default `.neo/conversations`) |
| `port` | `8094` | the port the server listens on |
| `host` | `127.0.0.1` | `127.0.0.1`: only this computer. `0.0.0.0`: the whole network (needs `api_key`) |
| `api_key` | *(empty)* | clients must send it as `Authorization: Bearer KEY`. Empty: no key |
| `reasoning` | `xhigh` | default reasoning effort: `off`, `low`, `high` or `xhigh`. A request can choose its own |
| `extra_args` | *(empty)* | more options for `server/solo_server.py` (see its `--help`) |

## Notes on the ones that matter

### `gpus`

A list, not a single number. `0` is one card; `0,1,2` is three, sharing one port. Each card keeps a complete copy of the
model, so a request runs at full single-card speed and the cards add up. There is no limit in the server; use as many as
the computer has. See [[Several cards]].

### `context`

64K by default. Larger contexts cost system memory, not card memory: the newest part of the conversation stays on the card
and older parts are read from the computer's memory as they are needed. A full 768K conversation takes about 10 GB of
memory besides the n-gram table. See [[Long conversations]].

### `ngram`

`auto` decides at each start: `ram` if the table fits with room to spare (about 46 GB free), else `drive`. Each start says
which it chose and why. The answers are the same either way. See [[Memory and the n-gram table]].

### `host` and `api_key`

By default the server listens on this computer only. Opening it to the network **requires** an API key; the server refuses
to start on a network address without one. The connection is not encrypted: use it in networks you trust, or behind a proxy
with TLS.

## Environment switches

These are for tests and comparisons; normal use needs none of them. They are read by the engine and the server, not by
`./neo`.

| switch | default | what |
| --- | --- | --- |
| `SOLO_BATCH` | unset | prompt tokens per forward call, same as `--batch`; unset chooses 2048, 1024 or 512 |
| `SOLO_LOOP_GUARD` | `nudge` | server default for the loop guard; see [[Loop guard]] |
| `SOLO_LOOP_ESCALATE` | `8192` | with `nudge`: end the reasoning if a loop goes on this many tokens after detection (0: never) |
| `SOLO_DRAFT_SET` | `engine/data/draft_set_qwen4.txt` | the MTP draft vocabulary: the 64K tokens the model generates most; empty means token ids 0..65535 |
| `SOLO_NGRAM` | `ram` | `ssd`: the n-gram table stays on the drive and its rows are read as needed |
| `SOLO_NGRAM_WARM` | `1` | with `SOLO_NGRAM=ram`: page the table and token embedding into the page cache in the background at load |
| `SOLO_CALIBRATE` | `1` | measure draft costs at load; `0` uses fixed costs, for repeatable drafting in A/B tests of outputs |
| `SOLO_GEMM_H2` | `1` | half2 prompt GEMM; `0` restores the fp32 GEMM |
| `SOLO_GEMM_N` | `1` | the k_gemmN family of prompt GEMMs; `0` restores the earlier half2 kernel |
| `SOLO_HALF2` | `1` | half2 for verify windows of 2-16 tokens; `0` restores fp32 |
| `SOLO_ATTN_S`, `SOLO_GDN2` | `1` | sparse prompt attention and the two-kernel prompt GDN; `0` restores the older kernels |
| `SOLO_GN_L`, `SOLO_GN_D64`, `SOLO_GN_D128`, `SOLO_GN_Q128`, `SOLO_GN_KSD`, `SOLO_D2L` | `1` | newer prompt GEMM kernels, tile sizes and weight layouts; `0` turns each off |
| `SOLO_ETINY` | `8` | a separate GEMM for expert tiles of at most this many tokens; `0` turns it off |
| `SOLO_ATTN_CELLS` | `80` | selected cells per block in the decode attention; `0` splits the work by position, as before |
| `SOLO_IDX_T`, `SOLO_GDN4`, `SOLO_HC_TAIL`, `SOLO_MTP_KV` | `1` | the newer indexer, decode GDN, decode hc chain and MTP catch-up; `0` restores the older ones |
| `NEO_GPUS` | unset | the cards for `server/run_unity.sh` when `--gpus` is not given; `./neo` sets it |
| `NEO_POOL_DEBUG` | unset | `1` logs every routing decision and handover to the server log |

`engine/build/solo_cli` runs the engine without the server (prompt logits, greedy generation, timing, perplexity).
