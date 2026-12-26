# Project Neo wiki

Project Neo is a CUDA inference engine for **Qwen4-35B-A3B** on one or more **Tesla P100** cards (16 GB, or [12 GB](12-GB-cards)). It was written
from scratch for `sm_60` and for this model's GGUF; it does not link ggml or llama.cpp (one ggml header is borrowed for the
quantized block layouts). The model sits in VRAM, on one card or split over two; what does not fit there comes from system memory as it is needed. It serves
OpenAI and Anthropic API requests with tool calls for agents.

**New in 1.2.0:** faster on every setup, most of all writing on one card ([[Performance]]); a full test for people who change Neo or port it to another card ([[Contributing]]).

**New in 1.1.0:** a list of the conversations on the [[Web page]], to delete some or all of them.

**New in 1.0.0:** any model on any card, or on two cards that work as one, side by side at one address ([[Models]]); a larger, more accurate model
for two cards; the 12 GB P100 ([[12 GB cards]]); 1M contexts for two conversations at once ([[Several conversations]]); models that come with a request and go when
idle ([[Everyday use]]); and updates from the [[Web page]]. Before you update: [Updating](Installation#updating).

**New in 0.11.1:** images are encoded on the card, about 0.6 seconds for a photo instead of 6 to 7, and without AVX2 instead of
minutes. It takes no VRAM from the text model ([[Images]]). Conversations stored by 0.11.0 are continued.

**New in 0.11.0:** the server can start with no model and leave the cards free (`load_at_start`), the [[Web page]] has an Unload
button on every loaded card, and the model list tells programs what the model can do. The engine is 0.10.2's.

**New in 0.10.2:** writing is about 18% faster at the model's own sampling settings, and about 5% greedy: a faster
sampler and better drafting ([[Performance]]).

**New in 0.10.1:** the [[Web page]] shows every conversation of a card in a tile of its own. The engine is 0.10.0's.

**New in 0.10.0:** a card can serve [[Several conversations]] at once, and a long prompt no longer stops the answers being
written; OpenAI's Responses API, and with it Codex CLI; Claude Code works ([[Setting up tools]]). Two things to do when you
update: rename `SOLO_*` settings of your own, and ask for reasoning if you use the Messages API
([Updating](Installation#updating)).

**New in 0.9.0:** prompts are read 15 to 18% faster with the same results ([[Performance]]), and a conversation restored after a
restart goes on exactly as before.

**New in 0.8.0:** drafting windows of 9 to 16 tokens are faster (a code edit at temperature 1.0: +7%), a
conversation branched far back resumes from what it shares, contexts up to 1M, "Check for updates" on the web page, and the switches are called `NEO_*` ([[Configuration]]). Conversations stored on the drive by 0.7.0 are read again, not continued
([[Long conversations]]).

**New in 0.7.0:** 7 to 9% faster decode on one card (drafting windows run in a new kernel), 322 tokens/s summed on
three cards ([[Performance]]), Anthropic's Messages API, constrained output (JSON schema, regex, grammar and strict
tools), log-probabilities, and a Prometheus `GET /metrics` ([[API]]). Conversations stored on the drive by 0.6.2 are read
again, not continued ([[Long conversations]]).

**New in 0.6.0: images and a web page.** The model reads PNG, JPEG and (since 0.6.1) WebP images in chat messages; the encoder runs on the card since 0.11.1
and an image is read once per conversation ([[Images]]). The server also serves a page at its own address: live speed,
cards, memory, drives and power, the recent requests and a timeline, the settings, and (if you turn it on) power limits,
clocks and fan curves ([[Web page]]).

**New in 0.6.1:** WebP images, and cards added and taken off from the web page while the server runs
([[Several cards]]).

![Project Neo Unity](https://raw.githubusercontent.com/JahadTK/Project-Neo/main/docs/images/neo-unity-cover.png)

This wiki is the long-form documentation. The [README](https://github.com/JahadTK/Project-Neo#readme) is the short version
and the place to start.

## Start here

| page | for |
| --- | --- |
| [[Installation]] | what you need, and `./neo setup` step by step |
| [[Everyday use]] | start, stop, status, logs, config, service, the web page's address |
| [[Troubleshooting]] | `./neo doctor`, the common failures, and what they mean |
| [[Configuration]] | every setting in `neo.conf`, with defaults |

## Using it

| page | for |
| --- | --- |
| [[API]] | the OpenAI and Anthropic APIs: endpoints, tool calls, reasoning, constrained output, logprobs, metrics |
| [[Setting up tools]] | Claude Code, Codex CLI and the official SDKs |
| [[Models]] | the four model files, loading them, two cards as one, names for apps |
| [[Web page]] | Monitor, Advanced and Hardware tabs, restarts, and the hardware helper |
| [[Images]] | PNG, JPEG and WebP input: turning it on, limits, encode times |
| [[Several conversations]] | several at once on one card: what to expect, and who waits |
| [[Several cards]] | copies of a model on many cards, and how conversations move between them |
| [[12 GB cards]] | the 12 GB P100: what it needs and how fast it is |
| [[Long conversations]] | contexts up to 1M, and conversations that are set aside and continued |
| [[Memory and the n-gram table]] | why 8 GB is enough, and RAM versus drive |
| [[Loop guard]] | what it detects, the modes, and when to turn it off |

## Understanding it

| page | for |
| --- | --- |
| [[How it works]] | the engine, the server, and the several-card design |
| [[Performance]] | measured speeds, and how they were measured |
| [[Numerics]] | precision, and how closely the engine matches llama.cpp |

## Project

| page | for |
| --- | --- |
| [[Building from source]] | the engine, the release file, and the toolchain |
| [[Contributing]] | layout, tests, benchmarks, and the rules this project keeps |
| [[Credits and licences]] | what is borrowed, and under which terms |

## What Project Neo is not

- **Not a general model runner.** It reads one architecture (`qwen4exp`) and runs four files of one model ([[Models]]).
- **Not for other cards.** It is built for `sm_60` and checks for a Tesla P100 at startup. Other cards
  do not work. The 12 GB P100 does since 1.0.0 ([[12 GB cards]]).
- **Not for Windows, WSL or macOS.** The P100 needs a real Linux install with the proprietary NVIDIA kernel module.
- **Not a chat web UI.** It is an API server, plus a small terminal chat (`./neo chat`). Its [[Web page]] watches and
  sets up the server; it does not chat.

## Version

This wiki describes **1.1.0**. Each release has its own notes on the
[releases page](https://github.com/JahadTK/Project-Neo/releases); the changelog is in the repository.
