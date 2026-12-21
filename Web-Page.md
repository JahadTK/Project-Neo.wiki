# Web page

Since 0.6.0 the server serves a page at its own address. Open it in a browser: `http://127.0.0.1:8094/` on the computer
itself, or its network address from another device if the server is open to the network. It is dark, refreshes every
second, and works on a phone.

![The web page](https://raw.githubusercontent.com/JahadTK/Project-Neo/main/docs/images/neo-web-monitor.png)

It has three tabs: **Monitor**, **Advanced** and **Hardware**.

## Monitor

- what the cards write now and how fast prompts were read, drafting, and parked conversations;
- the processor, memory, the drives (how full the space for stored conversations is, and their activity) and power (cards
  and processor, and tokens per watt-hour);
- every card in the computer, in number order: Project Neo's cards solid, the others dashed;
- the queue, the latest requests (click one for its details, or open the last 100), and a timeline of what each card did
  over the last 1 to 60 minutes.

Each panel opens a pop-up with more: every processor thread, each drive, each card's clocks, link and limits.

### A card's box

Since 0.10.1 a card's box has one tile for each conversation it can serve (its slots, see [[Several conversations]]), like the cores
of a processor. The box has the same size with one to four of them. A tile shows:

- the writing and the reading speed. What the slot does not do now is dimmed: that is the speed it had last;
- a graph of both over the last two minutes;
- a bar: how full the context is, or how far the prompt is read, with the time it still needs;
- the conversation, and how many tokens this answer has so far.

Above the tiles stand the speeds of the whole card and, with several slots, the `balance` and `prompt_order` in use. The count at the top
of the page is of conversations, not cards. A card that Project Neo does not use shows its load, power, memory and clock instead.
With many cards the tiles are narrower and leave out what does not fit; the pop-up has it all.

### Load the model here

A free P100 that the server does not use yet offers **"Load the model here"**. Since 0.6.1 the model loads there in about
15 seconds while the other cards keep serving; nothing restarts.

### Unload the model

A loaded card has **"Unload the model"** in the same place (since 0.11.0; before, only its pop-up had it, as "Take the model off this
card"). It asks on the card itself, with **Unload** and **Cancel** in place of the button. An answer being written is finished first.
Then the card hands its conversations to the other cards, which continue them without reading them again.

The last card can be unloaded only if the server was started with `load_at_start = off` or `idle_unload` is on; otherwise the button is there only with two
cards or more. With no card left, requests get an error until the model is loaded again, and conversations are kept
only if they are stored on the drive; the question says which. See [[Everyday use]].

The **Cards** setting on the Advanced tab does the same, one card at a time, and `gpus` in `neo.conf` follows. See
[[Several cards]].

## Advanced

The settings of `neo.conf`, each with an explanation. Some apply at once; a setting marked *restart* waits for **"Apply
and restart"**. Which is which: [[Configuration]].

**Context** offers the usual sizes, the most that fits with 2, 3 and 4 slots, and **custom**, a size of your own in K (since 0.11.0).

Under "Conversations", since 0.10.0:

| on the page | setting | applies |
| --- | --- | --- |
| At once on each card | `slots` | restart |
| When one reads and others write | `balance` | at once |
| When several prompts wait | `prompt_order` | at once |
| Kept for apps to continue | `responses_mb` | at once |

The two in the middle do nothing while a card serves one conversation at a time. See [[Several conversations]].

More engine options (drafting, the loop guard, prompt reading, image limits, the model name apps see) are under **"More
engine options"**. The server's log is at the bottom.

**"Check for updates"** (since 0.8.0) asks GitHub for the latest release when you click it, and only then: it shows the
installed version, the latest one and its release notes, and if it is newer, the command that updates (`./neo update`,
which tests the new version on your card before it replaces anything). The page itself never updates, and Project Neo never
looks by itself. Without a network, or when GitHub's limit of 60 questions an hour from your address is used up, it says so.

### Restarting

Since 0.11.0 the page first checks that the new settings can start. If they cannot, nothing is stopped and the page says why.

If no answer is being written and no conversation is parked, the server restarts at once. Otherwise the page asks first:

- **restart after the answers** in progress are finished (new requests are turned away until it is back), or **now**
  (the answers in progress are cut off, and their clients get an error that says so);
- whether to **store the parked conversations on the drive**, so they continue afterwards without being read again (those
  of 2,048 tokens or more). With storing on the drive off, parked conversations are lost by the restart and read again
  when they come back.

In 0.9.0 and earlier a restart from the page lost the conversations it said it kept; `./neo restart` did not. 0.10.0 fixes that.

The page reconnects by itself when the server is back. A server that was not started by `./neo` can save settings from the
page, but not restart; restart it yourself.

## Hardware

- the cards' power limit, clock cap and low idle clocks;
- the processor's boost, governor and power limit;
- each fan on the board: its own curve, a fixed speed, or a curve you drag on a temperature you choose, with full speed
  above a temperature as a safety.

Changes apply at once and last until the computer restarts; **"Save for boot"** keeps them.

### The helper

The Hardware tab needs a small helper that runs as the administrator. It is **off until you install it**:

```bash
sudo ./neo hardware enable            # --dry-run: try the page, change nothing
sudo ./neo hardware disable           # everything back as it was before the helper
./neo hardware status                 # is it running
```

`enable` installs the helper as a system service. Nothing changes on the computer until you change something on the page,
and saved settings are applied at boot only if you tick that on the page. With `--dry-run` the helper reads everything and
changes nothing. `disable` removes it; the saved settings stay in `/etc/neo/hardware.json` with "apply at boot" turned
off (since 0.8.0), so nothing of them is applied, also if the helper is enabled again, until you tick it on the page.

When the helper stops (and so with `disable`), everything it can change goes back to what it was before it first changed
anything: the fans to the board's own curves, and the cards' clocks, power limits and persistence mode and the
processor's boost, governor and power limit as they were (since 0.8.0; before, only the fans and the clocks went back).
That earlier state is kept in `/etc/neo/hardware-before.json` while the helper is installed, so a helper restarted after a
crash still knows it.

Other tools that set fans or clocks (fancontrol, CoolerControl) would fight with the helper. `enable` says so if it finds
one and asks before it goes on; `status` names them too.

## The API key

With an API key set, the page asks for it before it shows anything. **"Remember it on this device"** keeps it in that
browser.

A server open to the network without a key is allowed; the page and `./neo start` warn about it, because anyone on the
network can then use it.

## For programs

The page's data is at `GET /neo/stats` (and `/neo/settings`, `/neo/log`), with the same key as the API. Since 0.7.0 the
same figures are also at `GET /metrics` in the Prometheus text format, for a Prometheus or Grafana of your own; see
[Metrics](API#metrics).
