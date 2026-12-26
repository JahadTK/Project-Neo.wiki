# Contributing

## Layout

| path | what |
| --- | --- |
| `engine/src/` | the engine: GGUF loader, kernels, forward pass, drafting, sampling, C API (`libneo.so`) |
| `engine/tests/`, `engine/tools/` | kernel tests and microbenchmarks; `neo_cli`; `ref_llama` and `cmp_logits.py` for comparing with llama.cpp |
| `engine/third_party/` | ggml's `ggml-common.h` (block layouts and grid tables), `stb_image.h`, and libwebp's decoder; see [[Credits and licences]] |
| `engine/data/` | the MTP draft vocabulary |
| `neo`, `setup/` | the `./neo` command: setup, start and stop, doctor, update |
| `server/` | the server: `front.py` (the address, the page, passing requests on), `fleet.py` (which model is where), `worker.py` (one model's process), `neo_server.py` (a model's HTTP side and request path), `multi_gpu_server.py` (several cards), `pool.py` (routing and handover), `images.py` (image input), `anthropic_api.py`, `responses_api.py`, `lark.py` (grammars of custom tools), `constrain.py`, `logprobs.py` and `metrics.py`, its tests, and `run.sh` and `run_unity.sh` |
| `server/web/`, `server/monitor.py` | the web page and what it reads (`telemetry.py`: cards, processor, memory, drives) |
| `server/neo_hardware.py` | the Hardware tab's root helper (`sudo ./neo hardware enable`) |
| `release/` | how the ready-made engine is built and packed, and its notice |
| `tests/full_test.py` | every test in one command, for changes and ports ([below](#the-full-test)); not the benchmark |
| `bench/` | speed, perplexity and quality scripts (settings in `bench/env.sh`), texts, the draft corpus and raw results |
| `bench/charts/` | the scripts that draw the images in `docs/images/` |
| `docs/` | `UNITY-PLAN.md`: how the several-card server works, and every measurement behind it |

## Tests

| what | how |
| --- | --- |
| the HTTP side | `python3 server/tests/test_api.py http://127.0.0.1:8094` against a running server |
| tool calls | `python3 server/tests/test_tool_calls.py` (no server needed) |
| penalties, `logit_bias`, refused settings | `python3 server/tests/test_adjust.py http://127.0.0.1:8094` against a running server |
| constrained output | `python3 server/tests/test_constrain.py` (offline, the real tokenizer), `server/tests/test_constrain_live.py` (a running server) |
| the Anthropic API | `server/tests/test_anthropic.py`; `server/tests/anthropic_live.py` with Anthropic's own Python SDK against a running server |
| the Responses API | `server/tests/test_responses.py`; `server/tests/responses_live.py` with OpenAI's own Python SDK against a running server |
| several conversations on a card | `server/tests/test_slots.py` and `test_slots_cards.py` against a running server; `test_slots` in `engine/tests/` |
| the connection, stopping | `server/tests/test_http.py`, `server/tests/test_stop.py` (no card, no model) |
| logprobs, metrics, the web page's figures | `server/tests/test_logprobs.py`, `server/tests/test_metrics.py`, `server/tests/test_monitor.py` |
| images on a card next to other conversations | `server/tests/test_images_live.py` against a running server; `test_vision_gpu` in `engine/tests/` (card against processor) |
| several models: loading, unloading, passing requests on | `server/tests/test_fleet.py`, `server/tests/test_front.py` (no card, no model) |
| the list of conversations, deleting chosen ones | `server/tests/test_conversations_live.py` against a running server |
| who may ask what | `server/tests/test_security.py` |
| images, several cards | `server/tests/test_images.py`, `server/tests/test_pool.py` |
| the chat template | `python3 server/tests/test_render.py MODEL.gguf` |
| special tokens | `python3 server/tests/test_special.py http://127.0.0.1:8094 MODEL.gguf` |
| `./neo` itself | `python3 setup/tests/test_setup.py` |
| the update check | `python3 server/tests/test_updates.py` (a stand-in for GitHub's API) |
| the Hardware tab | `sudo python3 server/tests/hardware_live.py` on a machine without other fan or clock tools; `--dry` changes nothing |
| the engine | the targets in `engine/tests/`, built by CMake (among them `test_restore`, which compares a conversation taken up by another process byte for byte with one that went on, `test_logprobs` against a CPU reference, `duo_dump`, which compares the logits of two builds or of one card and two, `test_sample`, and `path_kl` for perplexity and KL of a forward path) |

**A card with less memory.** `NEO_TEST_VRAM=MiB` makes the engine and setup behave as if every card had only that much memory, in every size
decision; a list gives one number a card (`0,12190`: the second card only). 12190 stands for the 12 GB P100. It does not make the card slower.
`NEO_EXPERT_SLOTS=N` streams experts with N of 256 on the card, also where all fit; `NEO_EXPERT_GBS=6.2` holds expert transfers to
that speed (6.2: a PCIe 3.0 x8 link).

On GitHub, every push and pull request runs the tests that need no card (`.github/workflows/tests.yml`): setup, the pool,
tool calls, images, the Anthropic and the Responses API, the update check, the connection and stopping, the web page's figures, the `NEO_*` names (`server/tests/test_env_names.py`:
a note for each old `SOLO_*` name that is still set, the fingerprint's list of names that are not the engine's complete), constrained output against the model's real tokenizer (its first
11 MB from Hugging Face, no weights) with a CPU-only build of the constraint code, and the release engine built from the
pinned toolchain. `.github/ci/run.sh python|constrain|engine|pin` runs the same steps by hand.

## The full test

> **This is not the benchmark, and not needed to use Neo.** To see that an installation works: `./neo test` (seconds). To measure its speed: `./neo bench` (about four minutes).

Since 1.2.0, `tests/full_test.py` runs every test in one command. It is for people who changed Neo's code or ported it to another card, and it takes two cards completely for hours: about three on two
P100s. It checks

- the numbers: the logits of a fixed text by every way the engine computes them, twice, which must agree to the last bit; perplexity on two texts, for reading and for steps of 4, 12 and 16 tokens; one model on
  one card against two linked ones;
- the engine: storing, restoring and handing over conversations, four at once against each alone, logprobs against the processor;
- prompts of about 150 lengths, so that the last piece of a prompt has every size that another kernel handles, once more with everything that kernels leave out made invalid: what still reads it shows at once;
- the server: the APIs, tools, constrained output, images, 30 questions with known answers, a code hidden in a long document, and hundreds of requests that are repeated, continued and broken off;
- speed, for the report only.

```bash
bash engine/build.sh                                                    # the engine with its tests
python3 -m venv sdk && sdk/bin/pip install openai anthropic pydantic    # for two of the tests
python3 tests/full_test.py run --one IQ3_XXS-00001-of-00002.gguf --two UD-Q4_K_XL-00001-of-00002.gguf \
    --mmproj MMPROJ.gguf --sdk-python sdk/bin/python
```

It says what it is and asks before it starts (`--yes`: without asking). `--estimate` only says how long it takes, `--resume` goes on after an interruption. 16 GB of memory are enough; the models must be on an
SSD. A failure is shown at once in a red block and again at the end. A test that could not run makes the result INCOMPLETE, never passed. Misses that the P100 has too are listed as known.

At the end it names one file, `full-test-CARD-DATE.tar.gz`, with the report and all logs, without your user name, computer name and folders. `python3 tests/full_test.py compare THEIRS OURS` puts two reports of
the same model files next to each other: on the same kind of card the logits must be the same to the last bit; between different cards the script names the limits it uses. It also notices other model files,
changed tests, uncommitted code and tests that were left out.

**A pull request with a port or a change to the engine** needs a passed report from the card it is for. We then run the same code on P100s, where nothing may change or get slower. Keep code for another card
apart from the P100's, and send it in parts: support first, then each speedup.

## Benchmarks

The bench scripts read their paths from the environment (`bench/env.sh`): `NEO_MODEL`, `PYTHON`, `CUDA_HOME`, `BENCH_PY`
(the path to upstream Scream-P100's `bench/bench.py`) and the folder of texts that `bench.py` reads (its variable is
named in `bench/env.sh`), `LLAMA_CPP_BIN` (llama.cpp's `build/bin`, for `bench/llama_ref.sh` and `bench/ppl_compare.sh`),
`NEO_DATA` (token files for the precision gates) and `NEO_OUT` (results).

- `bench/matrix.py` measures every model on one card and on two that work as one: the tables of 1.0.0.
- `bench/ab.sh` alternates two builds on one card, A B A B, for a clean comparison.
- `bench/ctx_speed.py` measures prompt reading and decode at chosen prompt lengths.
- `bench/mixes.py` measures several conversations on one card: writing together, reading while others write, waiting.
- `bench/ppl_compare.sh` compares perplexity with llama.cpp.
- `bench/needle.py` and `bench/needle_long.py` check that a code hidden deep in a long prompt is found.

The charts in `docs/images/` are drawn by the scripts in `bench/charts/`, and each script says at its top which ones it draws
(`python bench/charts/v100_charts.py`: the charts of 1.0.0, from `bench/results-1.0.0`); they need
Pillow and the Windows fonts Georgia and Consolas (set `BENCH_FONTS` if they are not in `C:\Windows\Fonts`).

## The rules this project keeps

These are not style preferences; they are what keeps the numbers trustworthy.

1. **Weights are used exactly as stored.** Dequantization matches llama.cpp bit for bit; nothing is requantized.
2. **Numeric changes pass quality gates first.** Reordering floating-point sums, or a numeric change such as 0.7.0's
   16-product partial sums, is allowed only when quality gates pass (perplexity, logits against a reference, needles, long
   answers read), and the old arithmetic stays one switch away. Lossy shortcuts are not taken. See [[Numerics]].
3. **A change is verified or it is not claimed.** Every performance or correctness claim in this wiki was measured, with the
   scripts in `bench/` and the engine's tests; `docs/` and `bench/results-*` hold the measurements behind the earlier
   rounds.
4. **The loop guard is off for speed runs**, so the numbers are the plain engine's.

## Reporting a problem

Open an issue at <https://github.com/JahadTK/Project-Neo/issues> with the file that `./neo report` makes,
and what you ran. See [[Troubleshooting]].
