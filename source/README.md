# Simulator source code

The code of version 1.0.1. The whole simulator is one page, [`index.html`](index.html): the look, the drawing and the logic. Comments in the file mark where each part starts.

| Part | What it does |
| --- | --- |
| `data` | The lamps, the 16 fault codes and the density settings. |
| `state` | What the baler is doing now, and the set points Photo state, Cold start and Auto run. |
| `machine` | How the rams, gate, platen, strapper and oil behave. |
| `coach` | Works out the next thing to do. |
| `panel drawing`, `controls` and `paint panel` | Draws the panel, takes your taps, and shows the lamps, gauge and display. |
| `machine view` | Draws the cutaway view of the baler. |
| `highlight color` | The 16 colors to choose from. |
| `lessons` | The steps of each lesson, and what counts as done. |
| `sound` and `page` | The sounds, the bale tickets, the fault buttons and the clock that runs it all. |

## Build it
There is nothing to compile. Change `index.html` and open it in a browser.

To test from the browser's console, `baler.S` holds the state of the machine and `baler.begin(0)` starts lesson 1.

To make the zip you need Python. Run this command in this folder:

```
python -m zipfile -c BalerPanelSimulator.zip index.html
```

The `index.html` inside is identical to the one in `builds/1.0.1`. The zip's own SHA-256 differs, because a zip also stores dates.

The online simulator is published separately. A change here does not show up there by itself.
