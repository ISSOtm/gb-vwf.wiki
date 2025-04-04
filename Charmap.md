The [charmap] is, by default, only available to `vwf.asm`; but it's easy to make it available to other files (typically, ones where the actual strings would be defined).

Simply define a symbol called `PRINT_CHARMAP`, and `charmap` lines will be emitted to standard output.
It's possible to save those lines into a file that can then be included, for example:

```bash
rgbasm -w -DPRINT_CHARMAP -DVWF_CFG_FILE=vwf_config.inc src/gb-vwf/vwf.asm >vwf_charmap.inc
```

...and then

```asm
INCLUDE "vwf_charmap.inc"
```

## `.tbl` file

gb-vwf also supports generating [`.tbl` files], by defining a symbol called `PRINT_TBL`.
Those files can be useful for debuggers.
For example:

```bash
rgbasm -w -DPRINT_TBL -DVWF_CFG_FILE=vwf_config.inc src/gb-vwf/vwf.asm >game.tbl
```

[charmap]: https://rgbds.gbdev.io/docs/rgbasm.5#Character_maps
