# Troubleshooting

Start with `./neo doctor`. It checks the computer and changes nothing, and its report holds no names or paths, so you
can paste it into a GitHub issue.

```bash
./neo doctor
```

It reports the system, the cards, the driver, the models and the engine, and marks problems `FAIL` with what to do.

## The server does not start

`./neo start` prints the last lines of the log and a hint. The common causes:

| message | what it means |
| --- | --- |
| *Card N has X MiB free; a 64K context needs about 15500* | another program holds the card. Project Neo never stops programs it did not start. Close it, or load the model on another card (`./neo load ista 1`). |
| *No model is loaded: load it on the web page or with ./neo load* | an answer to a request: no model is on a card, because the server runs with `load_at_start = off`, or the models were taken off for being idle (`idle_unload`; the message says so). `./neo load`. |
| *... is not loaded: load it on the web page or with ./neo load ...* | the request names a model that is on this computer but on no card. Load it, let requests load it (`./neo config load_on_request last`), or name a loaded one ([[Models]]). |
| *Before that, ... is unloaded from card ...* | another model is in the way. `./neo load ... --switch` unloads it first. |
| *Cards are chosen when a model is loaded* / *Models are not a setting any more* | a command from before 1.0; the line below the message is what to type now. |
| *Not restarted, because the new settings cannot start* | the web page checked the new settings first; the running server was left alone. The message says which setting. |
| *cannot write into each other's memory* (in the log) | two linked cards exchange data through system memory, which is slower. Usually the IOMMU is on: [[Models]]. With 1.0.0 the load never ends instead: update. |
| *the card sees pinned memory at another address* | 1.0.0 beside a much older NVIDIA card: update to 1.1.0. |
| *Port 8094 is already used by ...* | another program took the port. `./neo config port 8095`. |
| *The engine that belongs to this version is missing* | the code changed without a matching engine. `./neo setup` fetches the right one. |
| *The Python packages for this version are missing* | same: `./neo setup`. |
| *Missing or incomplete: the model* | a model file is absent or truncated. Connect the drive, or `./neo setup`. |
| *Card N is not there* / *is a ..., not a Tesla P100* | the command names a card that is not a usable P100. |
| *this model file uses the tensor type ...* | Neo does not read that type; the message names it and the tensor. `./neo models` lists the files Neo runs. |
| *A 12 GB card holds only a part of the model's experts ...* | the rest stay in 12.6 GB of system memory, and that much is not free. See [[12 GB cards]]. |
| *cannot listen on ...: Address already in use* | the port is taken; see above. |
| *N conversations at once on a card do not fit with a context of ...K each* | each slot has the whole context. Choose fewer slots or a shorter context; the message says what fits. See [[Several conversations]]. |

## The card is not seen at all

If `nvidia-smi` does not list the P100:

- turn on **"Above 4G Decoding"** in the BIOS;
- check the power cable: the P100 takes the **processor (EPS)** type, not a PCIe one;
- `sudo dmesg | grep -i nvrm` shows the driver's complaints.

`./neo doctor` distinguishes "no P100" from "a P100 is present but the driver does not see it".

## The driver is too old, or too new

Project Neo needs **525 to 580** with the proprietary kernel module. 580 is the last branch that supports the P100.
Newer drivers do not, and neither do packages ending in `-open`.

`./neo doctor` prints the exact command for your distribution.

## Answers are slow, or the first token takes a long time

- A long prompt is read before the answer starts: about 60K tokens take a minute. With `stream` the server sends a comment
every 10 seconds so clients do not time out.
- With `ngram = drive`, the first prompt after a start reads rows from the SSD. `./neo config ngram ram` avoids that if the
  table fits in memory.
- If the model is loading, `/health` answers `503` and `./neo status` says `loading`.

- Another request may be ahead of yours: by default a card serves one at a time, and `./neo status` shows how many wait.
  [[Several conversations]] lets a card serve up to four side by side. With that on, each is slower while others run.

See [[Performance]] for the numbers to expect.

## A setting stopped working after an update

`SOLO_*` names are not read any more since 0.10.0. `./neo logs` has a line for each one that is still set, for example `neo:
SOLO_PARK_GB is set but not read any more; its name is NEO_PARK_GB`. Rename it where you set it. See
[the names](Configuration#the-names-since-080).

## No reasoning on the Messages API

Since 0.10.0 the model reasons there only if the request has a `thinking` field. Send `"thinking": {"type": "adaptive"}`. See
[Reasoning in the Messages API](API#reasoning-in-the-messages-api).

## Codex stops with "ran out of room in the model's context window"

Set `model_context_window` in `~/.codex/config.toml` to Neo's context size. See [[Setting up tools]].

## Claude Code says the prompt is too long, or does not start

Its context is larger than Neo's, or Neo is older than 0.10.0. Set `CLAUDE_CODE_MAX_CONTEXT_TOKENS` to Neo's context, or give
Neo a larger one. See [[Setting up tools]].

## A schema is refused

The message names the keyword and where it is. `minimum` and `maximum` work for `type: "integer"` since 0.10.0, but not for `number`. See
[Constrained output](API#constrained-output).

## The model repeats itself

The loop guard catches this by default. Text that is *asked* to repeat verbatim ("write this line 150 times") is flagged
after about 22 copies; send `"loop_guard": "off"` for such requests. See [[Loop guard]].

## A client times out on a long prompt

Use `stream: true`, or set a long timeout. A non-streamed request answers only when the whole answer is ready. See
[[API]].

## Several cards: a request went to another card

That is the design: a conversation parked on a card that is busy is handed to a free card and continues there, with the
same answer. Until 0.9.0 the opposite could happen too: agents with the same system prompt and tools waited for each other while a card
was free. 0.10.0 fixes that. `NEO_POOL_DEBUG=1` logs every routing decision and handover. See [[Several cards]].

## Out of memory, or the computer swaps

- The n-gram table is the big consumer. `./neo config ngram drive` moves it to the SSD, at nearly the same speed.
- A 768K context takes about 10 GB of memory besides the table. `./neo config context 64K` gives it back.
- `conversations_ram` bounds what set-aside conversations may take; `0` turns them off.

See [[Memory and the n-gram table]].

## Reporting a problem

Open an issue at <https://github.com/JahadTK/Project-Neo/issues> with:

- the file `./neo report` makes, `neo-report.txt`: the check above, your settings, the running server and the log of this start and the
  one before. Names, paths, addresses, keys and conversation text are left out (requests are only counted, and the log keeps only
  words that Neo's own source contains; what was cut shows as `...`). Nothing is sent: read it, then attach it;
- what you ran, and what happened instead.
