# Installation

Project Neo installs into its own folder and needs no administrator rights. Setup never uses `sudo` and installs nothing
outside the folder, except the models if you choose another place for them. Only the [[Web page]]'s optional hardware
helper needs `sudo` (`sudo ./neo hardware enable`), and only if you want it.

## What you need

| | |
| --- | --- |
| card | one or more **Tesla P100**, 16 GB or, since 1.0.0, 12 GB ([[12 GB cards]]), each with nothing else on it: Project Neo uses nearly all of a card's memory. Other cards do not work. |
| system | 64-bit Linux with glibc (Ubuntu, Debian, Fedora, Rocky and others) and **Python 3.9 or newer**. Windows, WSL, macOS and Alpine are not supported. Setup was tested in clean images of Ubuntu 22.04 and 24.04, Debian 12, Fedora 45 and Rocky Linux 9. |
| driver | **NVIDIA driver 525 to 580**, with the proprietary kernel module. 580 is the last branch that supports the P100; newer ones do not, and neither do the packages ending in `-open`. |
| memory | **8 GB at least**, the same for one card or three: the 41 GB n-gram table is shared by every card and counted once. With about 46 GB free (a 64 GB computer) it is kept in memory, which is fastest; with less, it is read from an SSD, which is nearly as fast, or the [small table](Memory-and-the-n-gram-table#the-small-table) (about 29 GB free) is kept in memory. A 12 GB card needs 12.6 GB more. See [[Memory and the n-gram table]]. |
| drive | an **SSD**, with about 58 GB free. A hard disk is not suitable, unless the n-gram table fits into memory. |
| processor | any 64-bit Intel or AMD processor. Images need AVX2 to be practical: about 5 seconds for a photo, against a minute and a half or more without it. |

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
2. **which model file** (see [The model files](#the-model-files) below; ISTA's is the default);
3. **where the models are**, or where they should go;
4. **the context size** (64K by default, up to 1M);
5. **the port** (8094 by default);
6. **this computer only, or the whole network** (an API key is advised for the network: Enter takes a random one, `-` means none);
7. **image input** (PNG, JPEG and WebP in chat messages, off by default): it needs the image projector, a 0.9 GB download, and
   about 2 GB of memory; text answers are the same either way. See [[Images]].

Then it downloads the ready-made engine (37.5 MB), the server's Python packages and the model (56.5 GB, or whatever part of
it you do not have yet, plus the image projector if you turned images on), checks everything, starts the server and tests it. **No compiler and no CUDA toolkit are
needed.** If it is interrupted, run it again and it continues.

## The model files

Setup offers two builds of Qwen4-35B-A3B, and a third, smaller one is there for `./neo config`. The first two are IQ3_XXS GGUFs quantized with GSQ-RCO, both run on the same
engine at the same speed, and both use the same 41 GB n-gram table, byte for byte; only the 15.5 GB of weights differ.

| choice | file | what it is |
| --- | --- | --- |
| `ista` (default) | [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | the original model, quantized by ISTA-DASLab |
| `swift` | [ukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF) | UkisAI's fine-tune of it, trained to think for fewer tokens, quantized with ISTA's allocations |
| `iq2s` (since 1.0.0) | ISTA's repository | the original in fewer bits (13.4 GB): smaller on the card and less accurate, see below |

All are Apache 2.0. `--variant ista|swift|iq2s` chooses without asking. To switch later, `./neo config variant swift` (or
`ista`): the other file is used if it is already there, otherwise setup asks and downloads only its 15.5 GB into the
model's folder; the table stays where it is. `./neo status` and `./neo doctor` say which one is configured. A
conversation stored by one file is never continued by the other; after a switch it is read again. How the two compare
on this engine: [[Performance]].

**IQ2_S.** `./neo config variant iq2s` runs `Qwen4-35B-A3B-GSQ-RCO-IQ2_S` (13.4 GB, ISTA-DASLab, the same repository and n-gram table).
It takes 12.4 GB of the card instead of 14.5, so longer contexts fit (two conversations of 1M even with a 32-bit index, four of 1M
with 16 bits). It is less accurate: perplexity 1.2% (code) and 1.4% (documentation) higher at 32K, 3% higher on documentation at 512.
Six of its matrices are IQ1_S, which Neo loads as IQ1_M, value for value (checked against ggml's own code on all of them).
We suggest it only where a context does not fit otherwise.

## First run

```bash
./neo chat                       # a small chat in the terminal
```

or point any OpenAI-compatible program at `http://127.0.0.1:8094/v1`. An Anthropic SDK takes `http://127.0.0.1:8094`. See [[API]], and [[Setting up tools]] for
Claude Code, Codex CLI and the SDKs. The same address without
`/v1`, `http://127.0.0.1:8094/`, opens the [[Web page]] in a browser.

## Network access

By default the server listens on this computer only. Open to the network, an API key is advised
(`Authorization: Bearer KEY`). When you choose the network, setup asks:

```
API key (Enter takes this random one; - for none, so anyone on the network can use it)
```

Since 0.6.0 a server open to the network **without** a key is allowed instead of refused: answer `-`, and `./neo start`,
`./neo status` and the web page warn that anyone on the network can use it. Setup keeps that choice when it is run again.
For scripts, `--yes --network` takes a random key unless `--api-key KEY` is given. The connection is not encrypted; use it in networks you trust, or behind a proxy with TLS.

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
| `--variant ista\|swift\|iq2s` | which model file (default `ista`) |
| `--models DIR` | where the models are, or where to download them |
| `--ngram DIR` | keep the 41 GB n-gram table in another folder or on another drive |
| `--ngram-in auto\|ram\|drive` | keep the table in memory, or read it from the drive |
| `--context 64K..1M` | context size |
| `--slots 1..4` | conversations at once on each card (default 1; setup does not ask). See [[Several conversations]] |
| `--port PORT` | the port the server listens on |
| `--local` / `--network` | who can reach the server |
| `--api-key KEY` | the key clients must send |
| `--images on\|off` | image input; `on` downloads the 0.9 GB image projector (default off) |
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
before 0.5.1 keeps the ISTA file, and `./neo config variant swift` switches afterwards if you want to). A conversation
stored by one model file is never continued by the other: its stored state is tied to the file, so after a switch it is
read again. `./neo update --rollback` goes back to the version before. Project Neo never looks for updates by itself.

**To 0.11.0:** nothing to do. Conversations stored by 0.10.0 to 0.10.2 are continued.

**To 0.10.2:** nothing to do. Conversations stored by 0.10.0 and 0.10.1 are continued.

**To 0.10.1:** nothing to do. Conversations stored by 0.10.0 are continued.

**To 0.10.0:**

- **Conversations stored on the drive by 0.9.0 are continued.**
- **Rename your own `SOLO_*` settings to `NEO_*`,** if you set any in a shell profile, a script or a service file. The old names are not
  read any more; the log names each one that is still set. `neo.conf` needs no change
  ([the names](Configuration#the-names-since-080)).
- **The Messages API reasons only when asked.** A program that uses `/v1/messages` and wants the model to reason must send a
  `thinking` field ([Reasoning in the Messages API](API#reasoning-in-the-messages-api)). The OpenAI APIs are as before.
- Two requests that went through are now refused: `max_tokens: 0` in the OpenAI APIs (leave it out for no limit), and a
  Messages request that ends with a message of the assistant's (prefill).
- Nothing else has to be set. One card serves one conversation at a time until you change `slots` ([[Several conversations]]).

**To 0.9.0:** nothing to do. Conversations stored by 0.8.0 are continued.

**To 0.8.0:** conversations stored on the drive by 0.7.0 are read again, not continued ([[Long conversations]]).

**To 0.7.0:** conversations stored on the drive by 0.6.2 (`conversations_disk`) are read again, not continued. 0.7.0's
drafting windows add up their sums differently (see [[Numerics]]), which changes the K/V rows and recurrent state a
conversation stores, so the engine's stored-state version went up. The old files stay on the drive and are ignored (the
log says how many at the start); they are the first to be deleted when space is needed. See [[Long conversations]].

**From 0.5.1,** run this once first, in your Project-Neo folder:

```bash
echo '* -text' >> .git/info/attributes
```

0.5.1 stored five files with Windows line endings while asking git for Linux ones, so its `./neo update` finds them
"changed by hand" and stops. Nobody changed them; this line tells git to compare them as they are. Versions from 0.6.0
on ignore such differences by themselves.

**From a version without `./neo`** (before 0.3.0), run these two once, in your Project-Neo folder:

```bash
git stash && git pull
./neo setup
```

(`git stash` puts aside files you may have changed; `git stash pop` brings them back.) Setup finds the models you already
have and asks before it uses or downloads anything. Starting the server by hand with `server/run.sh` still works.

## Uninstalling

```bash
./neo uninstall
```

removes what setup made, and the models only if you say so separately.
