# Web page

Since 0.6.0 the server serves a page at its own address. Open it in a browser: `http://127.0.0.1:8094/` on the computer
itself, or its network address from another device if the server is open to the network. It is dark, refreshes every
second, and works on a phone.

![The web page](https://raw.githubusercontent.com/JahadTK/Project-Neo/main/docs/images/neo-web-monitor.png)

It has three tabs: **Monitor**, **Advanced** and **Hardware**.

## Monitor

- what is written and read now, all cards, models and conversations together, or the last total there was, dimmed, when nothing runs (since 1.1.0); each with the highest value so far (since
  1.0.0, kept across restarts); drafting, and parked conversations;
- the processor, memory, the drives (how full the space for stored conversations is, and their activity) and power (cards
  and processor, and tokens per watt-hour);
- the loaded models, each with its cards, and the cards that are free or used by another program;
- the queue, the latest requests (click one for its details, or open the last 100), and a timeline of what each card did
  over the last 1 to 60 minutes.

Each panel opens a pop-up with more: every processor thread, each drive, each card's clocks, link and limits.

### A model's box

Since 1.0.0 each loaded model has a box in its own colour, with its context, its name for apps and the cards it runs on. **Two cards that serve it together are drawn
linked.** Copies of a model on several cards have a box each.

A box has one tile for each conversation it can serve (its slots, see [[Several conversations]]), like the cores
of a processor. The box has the same size with one to four of them. A tile shows:

- the writing and the reading speed. What the slot does not do now is dimmed: that is the speed it had last;
- a graph of both over the last two minutes;
- a bar: how full the context is, or how far the prompt is read, with the time it still needs;
- the conversation, and how many tokens this answer has so far.

Above the tiles stand the speeds of all its conversations together. The count at the top
of the page is of conversations, not cards. A card that Project Neo does not use shows its load, power, memory and clock instead.
With many cards the tiles are narrower and leave out what does not fit; the pop-up has it all.

### Conversations

Since 1.1.0. Click **Parked**, or **"Conversations"** at "Queue and parked": every conversation that no request is using, of all models, also of those that are not loaded. Each row has its
name (the one on the tiles and in the recent requests), the model, whether it is on a card, in memory or on the drive, its tokens, its size and when it was last used.

- **"Delete chosen"** deletes the ones you tick, **"Delete unused"** those that nobody went on with for the time set at Advanced, Conversations
  (`conversations_unused`; 0, the default: all of them, as `./neo forget`). Both ask first.
- One in use is not in the list and never deleted, nor is one that has gone on since the list was made.
- Your apps keep their own chats: a deleted conversation that goes on is read again from its start.
- The text of a conversation is not shown.

### Load a model

**"Load a model"** (since 1.0.0; a free card has the button too) opens a window with everything a load needs:

- **the model.** Each says what it is, whether it is loaded, and what it would have to download;
- **the cards.** With two or more, choose **Work together as one** (a line then links the two) or **A copy on each**. A card that does not fit the model, or that another program
  uses, cannot be chosen and says why;
- **the context, how many conversations at once, and the index precision.** What does not fit is grey and says what would.

Below that stands what will happen: which cards, and what is unloaded first. The button then reads Load, Swap or Reload. Nothing else restarts: other models go on
answering. "Change" on a model's box opens the same window for it.

### Unload

**"Unload"** on a model's box asks there, with **Unload** and **Cancel** in place of the button. An answer being written is finished first. If the model has copies on other
cards, only this one goes and hands its conversations to the others, which continue them without reading them again; **"Unload all"** takes them all. Without a copy
left, the model's conversations are kept only if they are stored on the drive; the question says which. See [[Everyday use]].

## Advanced

The settings of `neo.conf`, each with an explanation. Some apply at once; a setting marked *restart* waits for **"Apply
and restart"**. Which is which: [[Configuration]].

Which model runs where, its context and its conversations at once are chosen on the Monitor since 1.0.0. **Names for apps** lists each model's name, which can be changed.

Under "Conversations", since 0.10.0:

| on the page | setting | applies |
| --- | --- | --- |
| When one reads and others write | `balance` | at once |
| When several prompts wait | `prompt_order` | at once |
| Kept for apps to continue | `responses_mb` | at once |

The first two do nothing while a card serves one conversation at a time. See [[Several conversations]].

More engine options (drafting, the loop guard, prompt reading, image limits) are under **"More
engine options"**. The server's log is at the bottom.

**"Check for updates"** (since 0.8.0) asks GitHub for the latest release when you click it, and only then: it shows the
installed version, the latest one and its release notes. Project Neo never looks by itself. Without a network, or when GitHub's limit of 60 questions an hour from your address
is used up, it says so.

**"Update"** (since 1.0.0) appears when there is a newer version. It does what `./neo update` does: the new version is downloaded while the server goes on, answers in progress are
finished, the new version is tested on your card, and it replaces the old one only if that went well. The page shows each step and comes back by itself. If the test fails, or the
new version does not start, the old one runs again and the page says why. **"Go back"** undoes the last update. A folder that is not a git clone, or that has changed files, cannot
update itself; the page says so.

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
