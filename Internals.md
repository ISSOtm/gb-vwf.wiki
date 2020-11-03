# Internals

This is a description of how `gb-vwf` works internally. Treat this as a guide to hacking it, or a starting place if you want to contribute.

## Components

The first thing to consider is that the VWF engine is split in three parts. The "reader" (aka "refiller"), the "printer", and the "pen".

- The "reader" reads characters from the actual source into a RAM buffer, hence the alternative name "refiller", though it makes sense only from an internals point of view.
- The "printer" reads characters from the RAM buffer, and plots pixels onto tiles.
- The "pen" writes tiles to the tilemap as the "printer" draws.

The names "printer" and "pen" would be more intuitive the other way around, but it's too late to change, I guess.
