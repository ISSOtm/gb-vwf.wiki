# Internals

This is a description of how `gb-vwf` works internally.
Treat this as a guide to hacking it, or a starting place if you want to contribute.

## Components

The first thing to consider is that the VWF engine is split in three parts. The "reader", the "pen", and the "printer".

### Reader

The "reader" component reads the actual source data in ROM, and applies some transformations to the text.
Notably, this component performs the automatic line wrapping.
Some control characters are only processed by the reader (such as `CALL` and `JUMP`).

This component serves several purposes:
- It makes automatic line-wrap possible (due to the required lookahead, see below);
- It allows the "pen" to only read from RAM, and thus to live in ROMX (and it's *beefy*!)

However, it has several cons:
- It must be aware of the font data as well, and so has to keep track of much state separately from the "pen".

#### Line wrapping

This is actually really difficult to get right!
Doing proper line wrapping requires to "look ahead" by an entire word's length, since the decision must be taken *before* the word.
(Doing it for each character leads to an unpleasant effect, where words are printed at the end of the line, then move to the beginning of the following one. It looks really jarring.)

It is not possible to print a single pixel of the word before the line-wrapping decision is taken, as starting a new line includes resetting the "pen"'s horizontal offset within the tile.

Also, note that word wrapping (that is, breaking a word in the middle) is not supported in any capacity, including if a single word is wider than the line is.
Only line wrapping is supported, so please design your text with this in mind.

### Pen

The "pen" reads characters from the RAM buffer, and "paints" tiles.

It works with a two-tile buffer, since characters can overlap two tiles.
However, as soon as a tile is fully painted, it is "flushed" to VRAM.
This is the reason why characters cannot have opaque pixels on more than the first 9 columns: this system only guarantees that up to 9 columns are free (the first tile always has at least one, and the second is blank: 1 + 8 = 9).

### Printer

The "printer" component writes tile IDs to the tilemap to make the pen's output visible on-screen.

TODO
