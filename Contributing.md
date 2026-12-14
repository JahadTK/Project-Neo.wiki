# Contributing

## Layout

| path | what |
| --- | --- |
| `engine/src/` | the engine: GGUF loader, kernels, forward pass, drafting, sampling, C API (`libsolo_api.so`) |
| `engine/tests/`, `engine/tools/` | kernel tests and microbenchmarks; `solo_cli`; `ref_llama` and `cmp_logits.py` for comparing with llama.cpp |
| `engine/third_party/ggml/` | ggml's `ggml-common.h` (block layouts and grid tables), MIT |
| `engine/data/` | the MTP draft vocabulary |
| `neo`, `setup/` | the `./neo` command: setup, start and stop, doctor, update |
| `server/` | the OpenAI-compatible server, its tests, and `run.sh` |
| `release/` | how the ready-made engine is built and packed, and its notice |
| `bench/` | speed, perplexity and quality scripts, texts, the draft corpus and raw results |
| `bench/charts/` | the scripts that draw the images in `docs/images/` |
| `docs/` | design notes and the measurements behind them |

## Tests

| what | how |
| --- | --- |
| the HTTP side | `python3 server/tests/test_api.py http://127.0.0.1:8094` against a running server |
| tool calls | `python3 server/tests/test_tool_calls.py` (no server needed) |
| the chat template | `python3 server/tests/test_render.py MODEL.gguf` |
| special tokens | `python3 server/tests/test_special.py http://127.0.0.1:8094 MODEL.gguf` |
| `./neo` itself | `python3 setup/tests/test_setup.py` |
| the engine | the targets in `engine/tests/`, built by CMake |

## Benchmarks

The bench scripts read their paths from the environment (`bench/env.sh`): `NEO_MODEL`, `PYTHON`, `CUDA_HOME`, `BENCH_PY`
(the path to upstream Scream-P100's `bench/bench.py`), `STRATA_DIR` (the Strata v0.2.9 checkout `bench.py` reads its texts
from), `LLAMA_CPP_BIN` (llama.cpp's `build/bin`), `NEO_DATA` (token files for the precision gates) and `NEO_OUT`
(results).

- `bench/ab.sh` alternates two builds on one card, A B A B, for a clean comparison.
- `bench/ctx_speed.py` measures prompt reading and decode at chosen prompt lengths.
- `bench/ppl_compare.sh` compares perplexity with llama.cpp.
- `bench/needle.py` and `bench/needle_long.py` check that a code hidden deep in a long prompt is found.

The images in `docs/images/` are drawn by `bench/charts/unity_charts.py`; it needs Pillow and the Windows fonts Georgia and
Consolas (set `BENCH_FONTS` if they are not in `C:\Windows\Fonts`).

## The rules this project keeps

These are not style preferences; they are what keeps the numbers trustworthy.

1. **Identical IL is the score.** For the model work, text similarity misleads and is never reported as a result.
2. **Real code only.** Training, test and lesson data come from open-source code or the user's own projects, with the
   source and licence recorded per item. No synthetic code.
3. **Answer-changing shortcuts are not taken.** Reordering floating-point sums is allowed when quality gates pass; anything
   lossy needs approval.
4. **A change is verified or it is not claimed.** Every performance or correctness claim in this wiki was measured, and the
   measurement is in `docs/` or `bench/results-*`.
5. **The loop guard is off for speed runs**, so the numbers are the plain engine's.

## Reporting a problem

Open an issue at <https://github.com/JahadTK/Project-Neo/issues> with the output of `./neo doctor`, the last lines of
`./neo logs`, and what you ran. See [[Troubleshooting]].
