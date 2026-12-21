# Everyday use

`./neo` is the one command for everything. Run it with no arguments for the list.

| command | |
| --- | --- |
| `./neo start` | starts the server in the background and returns when it answers |
| `./neo stop` | stops it; an answer in progress gets a few seconds to finish, and is then cut off |
| `./neo restart` | both; it first checks that the settings can start (`--check`: only that) |
| `./neo load [CARDS]` | loads the model in a running server, on the cards of the `gpus` setting or the ones given (`0,1`) |
| `./neo unload` | takes the model off every card; the server goes on with none ([below](#a-server-with-no-model-loaded)) |
| `./neo status` | is it running, at which address, with which models; one line per card |
| `./neo test` | a quick test of the running server, with a tool call |
| `./neo bench` | a speed test of about four minutes that is the same for everybody, with a table to share |
| `./neo forget` | deletes the stored conversations after asking; those in use stay (see [[Long conversations]]) |
| `./neo report` | one text file for a bug report, without anything personal (see [[Troubleshooting]]) |
| `./neo chat` | a small chat in the terminal |
| `./neo logs` | the server's log (`-f` follows it, `-n N` shows N lines) |
| `./neo doctor` | checks the computer and changes nothing (see [[Troubleshooting]]) |
| `./neo config` | shows the settings; `./neo config context 768K` changes one |
| `./neo setup` | asks the questions again, for example to change the cards or the models folder |
| `./neo config variant swift` | the other model file (`ista` or `swift`); only its 15.5 GB are downloaded if it is not there |
| `./neo config images on` | image input: finds or downloads the 0.9 GB image projector, after asking; `off` turns it off again (see [[Images]]) |
| `./neo update` | gets the newest version (see [[Installation]]) |
| `./neo service on\|off` | starts the server automatically with the computer (off by default) |
| `http://127.0.0.1:8094/` | the web page: the server's own address in a browser (see [[Web page]]) |
| `sudo ./neo hardware enable` | the web page's Hardware tab: power limits, clocks and fans (`disable`, `status`; off by default) |
| `./neo uninstall` | removes what setup made |

## What `status` tells you

```
Project Neo 0.11.0
  address   http://127.0.0.1:8094/v1
  state     ready, up 2 minutes, 0 working, 0 waiting
  model     Qwen4-35B-A3B, GSQ-RCO (ISTA-DASLab) (variant ista)
  models    /data/models; n-gram table in memory
  context   65536 tokens, prompts read 2048 at a time
  images    on, PNG, JPEG and WebP
  card 0    Tesla P100-PCIE-16GB, 436 MiB free, 12 requests
  card 1    Tesla P100-PCIE-16GB, 436 MiB free, 9 requests, 1 conversations taken over, 0 handed on
  together  2 cards, one port; 7 conversations known
  process   12345, version 0.11.0
```

With one card the line reads `card` instead of `card N`, and there is no `together` line. The per-card counts are requests
served and conversations taken over or handed on; see [[Several cards]].

The `images` line says what the running server does; if `neo.conf` has changed since, it says so. With image input off
it reads `off (./neo config images on: 0.9 GB download, about 2 GB of memory)`.

If the code has changed since the server started, `status` says so and `./neo restart` picks it up.

## The web page

The server's own address in a browser, without `/v1`: `http://127.0.0.1:8094/` on the computer itself, or its network
address from another device if the server is open to the network. It shows the cards, speed, memory, drives, power and
the latest requests, and has the settings. It works on a phone. See [[Web page]].

## Hardware

```bash
sudo ./neo hardware enable            # --dry-run: try the page, change nothing
sudo ./neo hardware disable           # everything back as it was before the helper
./neo hardware status                 # is the helper running
```

These install or remove the small helper behind the web page's Hardware tab (power limits, clocks and fans). It runs as
the administrator and is off until you install it. Other tools that set fans or clocks (fancontrol, CoolerControl) would
fight with it; `enable` says so if it finds one. See [[Web page]].

## Starting after a reboot

By default nothing starts by itself. After a restart of the computer, run `./neo start` again, or turn the service on once:

```bash
./neo service on
```

That installs a systemd **user** service, so it runs when you log in, not before. `./neo service off` removes it.

## A server with no model loaded

Since 0.11.0 the server can start without the model and leave the cards free until you want it, for example with the service:

```bash
./neo config load_at_start off
./neo restart
```

The server then listens on its address and serves the web page, with nothing on the cards. Load the model with `./neo load` or with
"Load the model here" on the web page, and take it off with `./neo unload` or "Unload the model".

- **Nothing loads by itself**: not a request, not a health check, not a visit to the page. (Since 1.0.0 a request can, if you turn on
  `load_on_request`; see below.)
- Until it is loaded, every request gets HTTP 503 with "No model is loaded" ([[API]]).
- `./neo unload` finishes an answer in progress first. With storing on the drive on (`conversations_disk`), conversations of 2,048 tokens
  or more are stored and continue when the model is loaded again. Without it they are not kept, and are read again when they come back.
- The card keeps about 300 MB for the server until the server itself stops; the rest is free for other programs.
- With `load_at_start = on`, the default, the server keeps the model on at least one card; `./neo stop` frees them all. (Since 1.0.0
  not when `idle_unload` is on.)
- **Loaded by a request (1.0.0):** with `./neo config load_on_request first` a request loads the model when no card has it, and is answered
  then (10 to 60 seconds later, more from a hard disk). `first` is the first P100 that no other program uses; a number, or `0,1`, is always that card. All
  requests that come meanwhile wait for the same load; streams get a sign of life every 10 seconds, so apps do not give up. `/health`, `/v1/models`,
  counting tokens, `./neo status` and the web page load nothing. If no card is free, or the load fails, the request gets the error with the reason.
  **`./neo unload` pauses this** until `./neo load` (or Load on the page, or a restart of the server), because you wanted the card. With
  `./neo config after_unload load` (After unloading by hand, on the page) the next request loads it again instead, as after `idle_unload`. Together with
  `idle_unload` the model comes and goes as it is needed.
- **Off the cards when idle (1.0.0):** with `./neo config idle_unload 30` the model is taken off every card after 30 minutes without a request.
  Only requests for the model count, not `/health`, `/stats`, `/metrics` or the web page. A long answer is always finished first. `./neo status`,
  the log and the page say that it went for being idle, and so does the error requests get from then on. Conversations are kept as with
  `./neo unload` (above). On the web page the setting applies at once; with `./neo config`, at the next start.

## Settings

Settings live in `neo.conf`, a small text file next to `./neo`. Change one with `./neo config NAME VALUE` and apply it
with `./neo restart`, or edit the file directly, or use the web page's Advanced tab. Every setting is listed in
[[Configuration]].

```bash
./neo config context 768K
./neo config reasoning low
./neo config slots 2             # two conversations at once on each card
./neo restart
```

## Stopping cleanly

`./neo stop` sends SIGTERM. The server refuses new requests and gives the answers in progress a few seconds to finish
(`stop_grace` seconds, 8 by default). One that takes longer is cut off after its current step, and its client gets an error that says
so. Then the server **stores its conversations**, the running and the set-aside ones of 2,048 tokens or more, so they survive a restart when
`conversations_disk` is on. With tens of GB of them that can take minutes; `./neo stop` waits for it, and only a server that has
not ended after the grace and another 260 seconds is killed.

Before 0.10.0 a server that was stopped during a long answer could crash there and lose conversations, and the systemd service gave it
only 20 seconds. A service installed earlier gets the longer time with the first `./neo stop` or `./neo restart` of 0.10.0.

## Running by hand

`server/run.sh [CTX] [GPU] [PORT] [server args]` runs the server in the foreground on one card;
`server/run_unity.sh [CTX] GPUS [PORT] [server args]` does the same for several
(`server/run_unity.sh 65536 0,1,2 8094`). Both use the models, engine and Python packages of `./neo setup` if there are
any, or `NEO_MODEL` (split 1; split 2 must be next to it), `engine/build` and `PYTHON` (with `jinja2` and `tokenizers`).
