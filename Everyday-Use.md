# Everyday use

`./neo` is the one command for everything. Run it with no arguments for the list.

| command | |
| --- | --- |
| `./neo start` | starts the server in the background and returns when it answers |
| `./neo stop` | stops it; an answer in progress gets a few seconds to finish |
| `./neo restart` | both |
| `./neo status` | is it running, at which address, with which models; one line per card |
| `./neo test` | a quick test of the running server, with a tool call |
| `./neo chat` | a small chat in the terminal |
| `./neo logs` | the server's log (`-f` follows it, `-n N` shows N lines) |
| `./neo doctor` | checks the computer and changes nothing (see [[Troubleshooting]]) |
| `./neo config` | shows the settings; `./neo config context 768K` changes one |
| `./neo setup` | asks the questions again, for example to change the cards or the models folder |
| `./neo config variant swift` | the other model file (`ista` or `swift`); only its 15.5 GB are downloaded if it is not there |
| `./neo update` | gets the newest version (see [[Installation]]) |
| `./neo service on\|off` | starts the server automatically with the computer (off by default) |
| `./neo uninstall` | removes what setup made |

## What `status` tells you

```
Project Neo 0.5.1
  address   http://127.0.0.1:8094/v1
  state     ready, up 2 minutes, 0 working, 0 waiting
  model     Qwen4-35B-A3B, GSQ-RCO (ISTA-DASLab) (variant ista)
  models    /data/models; n-gram table in memory
  context   65536 tokens, prompts read 2048 at a time
  card 0    Tesla P100-PCIE-16GB, 436 MiB free, 12 requests
  card 1    Tesla P100-PCIE-16GB, 436 MiB free, 9 requests, 1 conversation taken over
  together  2 cards, one port; 7 conversations known
  process   12345, version 0.5.1
```

With one card the line reads `card` instead of `card N`, and there is no `together` line. The per-card counts are requests
served and conversations taken over or handed on; see [[Several cards]].

If the code has changed since the server started, `status` says so and `./neo restart` picks it up.

## Starting after a reboot

By default nothing starts by itself. After a restart of the computer, run `./neo start` again, or turn the service on once:

```bash
./neo service on
```

That installs a systemd **user** service, so it runs when you log in, not before. `./neo service off` removes it.

## Settings

Settings live in `neo.conf`, a small text file next to `./neo`. Change one with `./neo config NAME VALUE` and apply it
with `./neo restart`, or edit the file directly. Every setting is listed in [[Configuration]].

```bash
./neo config context 768K
./neo config reasoning low
./neo restart
```

## Stopping cleanly

`./neo stop` sends SIGTERM. The server refuses new requests, gives the answer in progress a few seconds to finish, and
**stores the conversations it has set aside** before it exits, so they survive a restart when
`conversations_disk` is on. If the process does not end within 90 seconds it is killed.

## Running by hand

`server/run.sh [CTX] [GPU] [PORT] [server args]` runs the server in the foreground on one card;
`server/run_unity.sh [CTX] GPUS [PORT] [server args]` does the same for several
(`server/run_unity.sh 65536 0,1,2 8094`). Both use the models, engine and Python packages of `./neo setup` if there are
any, or `NEO_MODEL` (split 1; split 2 must be next to it), `engine/build` and `PYTHON` (with `jinja2` and `tokenizers`).
