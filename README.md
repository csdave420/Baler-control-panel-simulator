# Baler-control-panel-simulator
A Simulator to Train personal on the equipment


A working copy of a two-ram baler's operator panel that runs in a web browser. Work the controls and a cutaway view shows the baler pressing, tying and ejecting bales while the lamps, pressure gauge and eject ram position display respond.

**This is a practice model, not the machine's program.** The layout and labels come from a photo of the real panel. The interlocks, timings, weights and pressures follow how two-ram balers generally work, so a real baler may behave differently. On the real machine, follow its manual and your lockout procedure.

## Run it

Download `index.html` and open it in any current browser on a computer or phone. There is nothing to install.

It works offline. With an internet connection it also loads two Google fonts (Barlow and Dosis); without one it uses your device's own fonts.

## What it does

- **Controls:** key, E-stop, pumps, selectors, strapper, printer and lamp test
- **Modes:** manual, semi-auto and auto
- **Lessons:** 13 guided lessons, from finding your way around the panel to a cold start and shutdown on your own
- **Coach:** tells you the next step and points to the control
- **Faults:** 16 fault codes to practise finding and clearing

Lesson progress is saved in the browser on that device only.

## Best guesses

Some plates on the real panel are worn away, so these positions are guesses:

- COMP. RAM: RET, OFF, ADV
- EJECT RAM: RET
- CONVEYOR: MAN, OFF, AUTO

## Files

- `index.html`: the whole simulator (page, styles and code in one file)
- `CHANGELOG.md`: what changed in each version
- `README.md`: this page
