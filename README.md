# Baler control panel simulator

A simulator to train personnel on a two-ram baler. It is a working copy of the operator panel, with a cutaway view of the machine that presses, ties and ejects bales as you work the controls.

**[Open the simulator](https://claude.ai/artifact/Wk6SJy65qM34RpSy6zoiEE)** in a browser on a computer or phone. There is nothing to install.

![The simulator tying the third wire on a bale. The baler is shown above the operator panel, with its lamps lit and the eject ram display reading 52.](docs/panel.jpg)

> [!WARNING]
> **This is a practice model, not the machine's program.** The panel layout and labels come from photos of the real one. The interlocks, timings, weights and most pressures are estimates, so the real baler may behave differently. On the real machine, follow its manual and your lockout procedure.

## Getting started

1. Open the simulator and tap **Lessons**.
2. Start with lesson 1. Each lesson sets the baler up and moves on when you have done the step on the panel.
3. Follow the highlight. It shows which control to use and which way to turn it. Turn **Coach** off to work without it.

<img src="docs/lesson-phone.jpg" alt="Lesson 5 on a phone. The EJECT RAM selector is highlighted with the words Turn to ADV." width="300">

## Lessons

| | Lesson | What it covers |
| --- | --- | --- |
| 1 | Find your way around | What the lamps, display and gauge tell you |
| 2 | Start it up | From cold to both pumps running, in the right order |
| 3 | One stroke by hand | Fill the box, press a load and bring the ram back |
| 4 | Make and eject a full bale | Last stroke, five wires and everything back home, in manual |
| 5 | Squeeze a part bale | Using the eject ram against the closed gate |
| 6 | Semi-automatic | One stroke for each press, then BALE MADE |
| 7 | Run it in automatic | Set up, start, change density and stop cleanly |
| 8 | Emergency stop and restart | Stop it, then bring it back the right way |
| 9 | Clear a shear jam | Code 04, from an overfilled charge box |
| 10 | Rescue an oversize bale | Make room with the decompression platen |
| 11 | Read and clear a fault code | Find it, name it, fix it and restart |
| 12 | Shut it down | Stop the feed, park the rams and turn off the power |
| 13 | On your own | Cold start to shutdown with no help, timed |

You can also run the baler freely in manual, semi-automatic or automatic, and set off any of the 16 fault codes, or a surprise one, to practise on.

## Best guesses

The lettering is worn off these selectors on the real panel, so their positions are guesses:

| Selector | Positions used here |
| --- | --- |
| COMP. RAM | RET, OFF, ADV |
| EJECT RAM | RET (OFF and ADV are readable) |
| CONVEYOR | MAN, OFF, AUTO |

If you know what they really say, or the baler does something differently, please open an [issue](../../issues).

## Using it offline

Download `index.html` and open it in a browser. The whole simulator is in that one file. Lesson progress and your highlight color are saved in that browser only.

## What's in this repository

- [`index.html`](index.html): the simulator
- [`CHANGELOG.md`](CHANGELOG.md): what changed in each version
- [`docs/`](docs): pictures for this page

`main` has the latest finished version. New work collects in `development` until it is ready.
