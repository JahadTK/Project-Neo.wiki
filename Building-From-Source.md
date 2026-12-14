# Building from source

Most people do not need this: `./neo setup` downloads a ready-made engine (26 MB) and needs no compiler and no CUDA
toolkit. This page is for building it yourself.

## The easy way: `./neo setup --build`

```bash
./neo setup --build
```

It first asks, then downloads a compiler, CMake and CUDA 12.6 (about 250 MB, pinned by SHA-256 in
`setup/toolchain-linux-64.lock`) into `.neo/toolchain`. **The system and the driver stay as they are.** The ready-made file
is made the same way (`release/pack.sh`), and its SHA-256 is pinned in `setup/engine.json`.

## With your own CUDA

With your own CUDA 12.x and a host compiler it accepts (gcc 13 or older for 12.6), `engine/build.sh` still works:

```bash
CUDA_HOME=/usr/local/cuda-12.6 CUDAHOSTCXX=g++-13 engine/build.sh     # into engine/build
```

`engine/build.sh` takes an optional build directory: `engine/build.sh build-mine`.

> CUDA 13 dropped `sm_60`, so the engine cannot be built with it. Use CUDA 12.x.

## What the engine needs

- CUDA 12.x with `nvcc`, and a host C++ compiler CUDA 12.6 accepts (gcc 13 or older).
- CMake 3.24 or newer.
- The build targets `sm_60` only; the engine checks for a Tesla P100 at startup.

## The release file

`release/pack.sh OUT_DIR [TOOLCHAIN]` builds the self-contained library for the version in `VERSION`, packs it for the
GitHub release, and pins its SHA-256 and the hash of the engine source in `setup/engine.json`. The library is built from a
copy with a fixed name, so it carries no paths of the machine that built it, and it is checked for that before packing.

## How the server finds the engine

`./neo` never uses an engine from another version: the library is keyed by a hash of everything it is built from
(`setup/neolib/engine.py`, `source_id`). If the code changes and the engine does not match, `./neo start` says so and
`./neo setup` fetches or builds the right one. That is deliberate: code and engine belong together.

## Tests

The engine has its own tests and microbenchmarks in `engine/tests/`, built by CMake alongside the library. See
[[Contributing]].
