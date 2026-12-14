# Installation

Project Neo installs into its own folder and needs no administrator rights. Setup never uses `sudo` and installs nothing
outside the folder, except the models if you choose another place for them.

## What you need

| | |
| --- | --- |
| card | one or more **Tesla P100 16 GB**, each with nothing else on it: Project Neo uses nearly all of a card's memory. Other cards do not work, and neither does the 12 GB P100. |
| system | 64-bit Linux with glibc (Ubuntu, Debian, Fedora, Rocky and others) and **Python 3.9 or newer**. Windows, WSL, macOS and Alpine are not supported. Setup was tested in clean images of Ubuntu 22.04 and 24.04, Debian 12, Fedora 45 and Rocky Linux 9. |
| driver | **NVIDIA driver 525 to 580**, with the proprietary kernel module. 580 is the last branch that supports the P100; newer ones do not, and neither do the packages ending in `-open`. |
| memory | **8 GB at least**, the same for one card or three: the 41 GB n-gram table is shared by every card and counted once. With about 46 GB free (a 64 GB computer) it is kept in memory, which is fastest; with less, it is read from an SSD, which is nearly as fast. See [[Memory and the n-gram table]]. |
| drive | an **SSD**, with about 58 GB free. A hard disk is not suitable, unless the n-gram table fits into memory. |
| processor | any 64-bit Intel or AMD processor; AVX2 is not needed. |

A P100 that the computer does not show at all usually needs **"Above 4G Decoding"** turned on in the BIOS, and its power
cable, which is the processor (EPS) type rather than a PCIe one.

## Install

```bash
git clone https://github.com/JahadTK/Project-Neo.git
cd Project-Neo
./neo setup
```

Setup asks a few questions and does the rest:

1. **which cards** to use (one, or several that share one port);
2. **which model file** (see [Two model files](#two-model-files) below; ISTA's is the default);
3. **where the models are**, or where they should go;
4. **the context size** (64K by default, up to 768K);
5. **the port** (8094 by default);
6. **this computer only, or the whole network** (the network needs an API key).

Then it downloads the ready-made engine (26 MB), the server's Python packages and the model (56.5 GB, or whatever part of
it you do not have yet), checks everything, starts the server and tests it. **No compiler and no CUDA toolkit are
needed.** If it is interrupted, run it again and it continues.

## Two model files

Since 0.5.1 setup offers two builds of Qwen4-35B-A3B. Both are IQ3_XXS GGUFs quantized with GSQ-RCO, both run on the same
engine at the same speed, and both use the same 41 GB n-gram table, byte for byte; only the 15.5 GB of weights differ.

| choice | file | what it is |
| --- | --- | --- |
| `ista` (default) | [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | the original model, quantized by ISTA-DASLab |
| `swift` | [ukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF) | UkisAI's fine-tune of it, trained to think for fewer tokens, quantized with ISTA's allocations |

Both are Apache 2.0. `--variant ista|swift` chooses without asking. To switch later, `./neo config variant swift` (or
`ista`): the other file is used if it is already there, otherwise setup asks and downloads only its 15.5 GB into the
model's folder; the table stays where it is. `./neo status` and `./neo doctor` say which one is configured. A
conversation stored by one file is never continued by the other; after a switch it is read again. How the two compare
on this engine: [[Performance]].

## First run

```bash
./neo chat                       # a small chat in the terminal
```

or point any OpenAI-compatible program at `http://127.0.0.1:8094/v1`. See [[OpenAI API]].

## Options for scripts

Every question has an option, so setup can run unattended:

```bash
./neo setup --yes --gpu 0 --models /data/models --context 64K --port 8094 --local
./neo setup --yes --multi-gpu 0,1,2 --models /data/models
```

| option | |
| --- | --- |
| `--gpu N` | which card, by the number `nvidia-smi` shows |
| `--multi-gpu N,N,...` | several cards on one port |
| `--variant ista\|swift` | which model file (default `ista`) |
| `--models DIR` | where the models are, or where to download them |
| `--ngram DIR` | keep the 41 GB n-gram table in another folder or on another drive |
| `--ngram-in auto\|ram\|drive` | keep the table in memory, or read it from the drive |
| `--context 64K..768K` | context size |
| `--port PORT` | the port the server listens on |
| `--local` / `--network` | who can reach the server |
| `--api-key KEY` | the key clients must send |
| `--find` | search all drives for the model files first (can take minutes) |
| `--no-download` | stop if a model file is missing instead of downloading it |
| `--skip-verify` | do not re-check the SHA-256 of model files that are already there |
| `--build` | build the engine from source instead of downloading it (see [[Building from source]]) |
| `--service` | also start the server automatically (a systemd user service) |
| `--start` | with `--yes`: start the server at the end |

`./neo setup --help` lists them all.

## Where things go

Everything Project Neo creates lives in the folder you cloned into:

| path | what |
| --- | --- |
| `neo.conf` | the settings (see [[Configuration]]); it can hold an API key, so do not share it |
| `.neo/` | the engine, the Python packages, the log, and the toolchain if you built from source |
| `.neo/server.log` | the server's log |
| `.neo/conversations/` | conversations set aside on the drive, if you turned that on |

The models go wherever you chose, by default a folder you pick during setup.

## Updating

```bash
./neo update
```

shows what is new and asks. The new version is downloaded, checked and **tested on your card before anything is
replaced**; if it fails, the installed version stays and is started again. Models and settings are kept (a setup from
before 0.5.1 keeps the ISTA file).
`./neo update --rollback` goes back to the version before. Project Neo never looks for updates by itself.

## Uninstalling

```bash
./neo uninstall
```

removes what setup made, and the models only if you say so separately.
