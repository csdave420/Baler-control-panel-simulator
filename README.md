# Baler control panel simulator

A simulator to train personnel on a two-ram baler. It is a working copy of the operator panel, with a cutaway view of the machine that presses, ties and ejects bales as you work the controls.

**This is for practice only.** It is a practice model, not the machine's program, so the real baler may behave differently. On the real machine, follow its manual and your lockout procedure.

[Patch notes](PATCH_NOTES.md) · [All builds](builds) · [Source code](source)

**Just want to try it?** [Open the simulator](https://claude.ai/artifact/Wk6SJy65qM34RpSy6zoiEE) in a browser on a computer or phone. There is nothing to install.

![The simulator tying the third wire on a bale. The baler is shown above the operator panel, with its lamps lit and the eject ram display reading 52](images/panel.jpg)

## Where to get everything

| What | Who needs it | Where to get it |
| --- | --- | --- |
| The simulator, online | Everyone who wants to practise | [Open the simulator](https://claude.ai/artifact/Wk6SJy65qM34RpSy6zoiEE) |
| Simulator 1.0.1, to keep on your PC | Anyone who wants to use it offline | [BalerPanelSimulator-1.0.1.zip](https://github.com/csdave420/Baler-control-panel-simulator/raw/main/builds/1.0.1/BalerPanelSimulator-1.0.1.zip) |
| An up-to-date web browser | Everyone | You probably have one already, such as Chrome or Edge |

## Use it offline
1. Extract `BalerPanelSimulator-1.0.1.zip` into a folder.
2. Double-click `index.html`. It opens in your browser. The whole simulator is in that one file.

Without internet the lettering looks a little different, because the fonts come from Google Fonts.

### Update the simulator
Extract the new zip and use the new `index.html` instead of the old one. The online version needs no updating.

## Learn the baler
1. Open the simulator and tap **Lessons**.
2. Start with lesson 1. Each lesson sets the baler up and moves on when you have done the step on the panel.
3. Follow the highlight. It shows which control to use and which way to turn it. Turn **Coach** off to work without it.

<img src="images/lesson-phone.jpg" alt="Lesson 5 on a phone. The EJECT RAM selector is highlighted with the words Turn to ADV." width="300">

| | Lesson | What you practise |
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

### Fault codes
Under **Break something** you can set off any of the 16 fault codes, or a surprise one. Run the baler until the code flashes on the display. Tap the fault again to repair it, then press MASTER START to clear the code.

## Work the panel
- **Selectors:** tap the left or right side to turn them.
- **Pump buttons:** tap to pull them out (run) or push them in (stop).
- **Lamps:** tap one to see what it tells you.
- **Start from a set point:** **Cold start** has everything off, **Auto run** is already baling, and **Photo state** is set like the photo of the real panel.
- **Speed:** 1×, 2× or 4×.
- **Coach:** highlights the next control. You can choose from 16 highlight colors.

## What is real and what is estimated
- **From photos of the real panel:** the layout and the labels.
- **Estimated, from how two-ram balers generally work:** the interlocks, timings, weights and most pressures.
- **Best guesses:** the lettering is worn off these selectors on the real panel.

| Selector | Positions used here |
| --- | --- |
| COMP. RAM | RET, OFF, ADV |
| EJECT RAM | RET (OFF and ADV are readable) |
| CONVEYOR | MAN, OFF, AUTO |

If you know what they really say, or the baler does something differently, please open an [issue](https://github.com/csdave420/Baler-control-panel-simulator/issues).

## Good to know
- Your lesson progress, bale tickets and highlight color are saved only in the browser you use.
- The online version and the zip don't share your progress.
