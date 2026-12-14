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
| *Card N has X MiB free; a 64K context needs about 15500* | another program holds the card. Project Neo never stops programs it did not start. Close it, or choose another card with `./neo config gpus`. |
| *Port 8094 is already used by ...* | another program took the port. `./neo config port 8095`. |
| *The engine that belongs to this version is missing* | the code changed without a matching engine. `./neo setup` fetches the right one. |
| *The Python packages for this version are missing* | same: `./neo setup`. |
| *Missing or incomplete: the model* | a model file is absent or truncated. Connect the drive, or `./neo setup`. |
| *Card N is not there* / *is a ..., not a 16 GB Tesla P100* | the `gpus` setting names a card that is not a usable P100. |
| *cannot listen on ...: Address already in use* | the port is taken; see above. |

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

See [[Performance]] for the numbers to expect.

## The model repeats itself

The loop guard catches this by default. Text that is *asked* to repeat verbatim ("write this line 150 times") is flagged
after about 22 copies; send `"loop_guard": "off"` for such requests. See [[Loop guard]].

## A client times out on a long prompt

Use `stream: true`, or set a long timeout. A non-streamed request answers only when the whole answer is ready. See
[[OpenAI API]].

## Several cards: a request went to another card

That is the design: a conversation parked on a card that is busy is handed to a free card and continues there, with the
same answer. `NEO_POOL_DEBUG=1` logs every routing decision and handover. See [[Several cards]].

## Out of memory, or the computer swaps

- The n-gram table is the big consumer. `./neo config ngram drive` moves it to the SSD, at nearly the same speed.
- A 768K context takes about 10 GB of memory besides the table. `./neo config context 64K` gives it back.
- `conversations_ram` bounds what set-aside conversations may take; `0` turns them off.

See [[Memory and the n-gram table]].

## Reporting a problem

Open an issue at <https://github.com/JahadTK/Project-Neo/issues> with:

- the output of `./neo doctor` (it holds no names or paths);
- the last lines of `./neo logs`;
- what you ran, and what happened instead.
