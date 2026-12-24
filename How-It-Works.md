# How it works

Project Neo is two pieces: a **CUDA engine** written from scratch for the P100, and a **Python server** that speaks the
OpenAI and Anthropic APIs and, with several cards, decides which card serves each request.

## The engine

`engine/src/`, built into `libneo.so` and called from Python through a small C API.

- **Written for `sm_60` and this model's GGUF.** It does not link ggml or llama.cpp; one ggml header is borrowed for the
  quantized block layouts (see [[Credits and licences]]).
- **The model sits in VRAM**: with the default file 14.03 GB per card, plus 0.49 GB for the MTP draft block. Where a model is larger than the card (the 12 GB P100, or `q4` on
  one 16 GB card) the experts used last stay on it, and the others are read from system memory when a token needs them ([[12 GB cards]]).
- **The default model file** is ISTA-DASLab's GSQ-RCO IQ3_XXS build: 3.25 bits per weight on average, a per-tensor mix of IQ1_M,
  IQ2_XXS, IQ2_XS, IQ2_S, IQ3_XXS, IQ3_S, IQ4_XS, Q4_K, Q5_K, Q6_K, Q8_0, BF16 and F32 chosen by GSQ + RCO. The engine
  dequantizes every type bit for bit as llama.cpp does (see [[Numerics]]). The other three files are mixes of the same kind ([[Models]]).
- **The forward pass** follows the `qwen4exp` graph: GDN (gated delta net), QSA attention with a block indexer for long
  contexts, hyper-connections, the PLE n-gram embedding, a 256-expert MoE router, and the output head.
- **Drafting** with the model's own MTP block and with n-gram lookup over the sequence so far. A drafted token is accepted
  only when it matches the model's own choice, so the output is a sample of the model itself; drafting changes speed, not
  what the model means.
- **Two cards as one** (1.0.0): each card holds half of every expert, of the recurrent layers' heads and of the attention heads, and runs the same steps. Twice a layer the two add
  their halves, a short window through mailboxes in each other's memory, a prompt's rows copied from card to card while both compute (`engine/src/duo.cu`). The halves of the experts have
  kernels of their own, one set for Q4_K to Q6_K and one for the IQ2 and IQ3 types.
- **Several conversations on one card** (0.10.0, off by default) have their own state each and share the weights and the work
  buffers. Between two layers of a prompt part, and between two steps, the card can go to another conversation
  (`engine/src/gate.cpp`). Conversations that write at the same time run their windows of 2 to 8 tokens as one step of the model, up to
  16 tokens together; longer windows run alone. Each one's numbers are computed as if it were alone.
- **All VRAM is reserved at startup**, before the server reports ready. Nothing is allocated after that, so a running
  server cannot run out of VRAM.

## The server

`server/`, Python, standard library plus `jinja2` and `tokenizers`.

- **The tokenizer and the chat template come from the GGUF itself**, so there is no separate tokenizer file to keep in
  step with the model.
- **One process in front, and one for each loaded model** (1.0.0). `server/front.py` has the address, the web page and the settings, and no model; it passes each request on to the
  process of the model it names (`server/worker.py`), byte for byte, which costs under a millisecond. `server/fleet.py` decides what goes where.
- **One request at a time per card**, in the order they arrived, or up to four side by side ([[Several conversations]]). A client that disconnects gives up its place, also during
  a long prompt read.
- **Long prompts** are read in chunks; a stream sends a comment every 10 seconds so clients do not time out.

| file | what |
| --- | --- |
| `server/front.py` | the address people use: the web page, the settings, `/v1/models`, and passing requests on (1.0.0) |
| `server/fleet.py` | which models are loaded and where; loading, unloading, and doing so for a request or when idle (1.0.0) |
| `server/worker.py` | the process of one loaded model (1.0.0) |
| `server/neo_server.py` | the HTTP side of a model, the tokenizer, the request path |
| `server/multi_gpu_server.py` | the same for several cards: copies, or two that work as one |
| `server/pool.py` | routing to cards and slots, and conversation handover between cards |
| `server/serving.py` | the queue, clients that leave, streams that stay alive |
| `server/tool_calls.py` | tool-call parsing and rendering |
| `server/anthropic_api.py` | Anthropic's Messages API, turned into the chat path and back (0.7.0) |
| `server/responses_api.py`, `server/lark.py` | OpenAI's Responses API, and the grammars of its custom tools (0.10.0) |
| `server/constrain.py` | constrained output: JSON schemas, regular expressions and grammars compiled for the engine (0.7.0) |
| `server/logprobs.py`, `server/metrics.py` | log-probabilities in OpenAI's formats, and `GET /metrics` (0.7.0) |
| `server/images.py` | image input |
| `server/updates.py`, `server/neo_hardware.py` | the check for updates, and the helper of the Hardware tab |
| `server/monitor.py`, `server/telemetry.py`, `server/web/` | the web page and what it reads (cards, processor, memory, drives) |

## Conversations and the store

A conversation is its tokens plus the state that cannot be recomputed from them: K/V rows, the indexer's keys, and the
recurrent state (GDN, PLE).

- **K/V rows and index keys live in pages of 4,096 tokens** in pinned system memory. A page, once full, never changes, so
  several conversations, and several cards, can share it.
- **The recurrent state lives in snapshots**, one per point a conversation can be resumed from.
- **A conversation is matched by its longest common token prefix** with the new prompt. That is why continuing a
  conversation costs about half a second instead of re-reading it, and why a client that drops the earlier reasoning still
  continues cheaply.
- **One store for all cards of a model**, so a parked conversation is a list of pages any card can pick up. That is what makes a
  handover take milliseconds. See [[Several cards]].

## What is on the card, and what is not

| | where |
| --- | --- |
| weights (14.03 GB) and the MTP block (0.49 GB) | VRAM, per card; half on each of two linked cards |
| experts that do not fit on the card | pinned system memory, once for all cards |
| the newest K/V rows and those used recently | VRAM |
| older K/V rows and index keys | pinned system memory, shared by all cards |
| the n-gram table (41 GB, the small one 21.8 GB, `q4`'s 11.5 GB) | system memory or the SSD, shared by all cards |
| the token embedding (1 GB) | system memory, shared by all cards |

See [[Memory and the n-gram table]] and [[Long conversations]].

## The C API

The engine exposes a small C API (`engine/src/api.cpp`; its functions are called `neo_*` since 0.10.0, `solo_*` before) that the server calls through `ctypes`: open and close, prefill a
prompt, step, cancel a read from another thread, read progress, and the statistics endpoints. With several cards it also
carries the device, the shared store, and the conversation handover.
