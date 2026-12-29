# Patch notes

Newest version first. Builds are kept in the [builds](builds) folder. The last number goes up for a fix, the middle one for something new, and the first one for a change that breaks how it worked before.

## Simulator 1.0.1 (28 December 2026)

**Only the GitHub page changed.** The simulator is the same as 1.0.0.

**Works with:** an up-to-date web browser, on a computer or phone.

### New
- A zip with the simulator, to keep on your own PC.
- A page about the [source code](source).

### Changed
- The README is rewritten, with a link to the online simulator, pictures and a list of the lessons.
- The repository has a new layout: the simulator is in `source`, the pictures are in `images`, and these patch notes replace `CHANGELOG.md`.

### Fixed
- The spelling of "personnel".

### Files
| File | SHA-256 |
| --- | --- |
| [BalerPanelSimulator-1.0.1.zip](builds/1.0.1/BalerPanelSimulator-1.0.1.zip) | `e077963ee978b815e708e5d6222485b96c09a87f444c9abeacf0c9a402e1d98b` |
| index.html (inside the zip) | `8fec1a2244844b7aee2b7acf812d3ef3875768acad32317e8e8ba30199418d11` |

## Simulator 1.0.0 (25 December 2026)

First numbered version. It is the same simulator that was added to this repository on 24 December 2026.

**Works with:** an up-to-date web browser, on a computer or phone.

### New
- **Working copy of the two-ram baler's operator panel,** with a cutaway view of the machine.
- **Manual, semi-automatic and automatic modes.**
- **Eject ram position display,** from 00 to 99, and a pressure gauge.
- **Full bales** at four density settings, with bale tickets.
- **Part bales,** squeezed with the eject ram or ended early with BALE MADE.
- **Oversize bales,** cleared by backing off the decompression platen.
- **16 fault codes** to set off, find and clear, plus a surprise fault.
- **13 lessons,** from finding your way around the panel to a cold start and shutdown on your own.
- **Coach** that highlights the next control, with 16 highlight colors to choose from.

### Good to know
- Some selector positions are guesses, because the plates are worn. They are listed in the [README](README.md#what-is-real-and-what-is-estimated).
- Timings, bale weights and some of the interlocks are guesses too.

### Files
The simulator is the same file as in 1.0.1, so use that zip.
