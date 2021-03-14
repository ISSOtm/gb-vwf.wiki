# How-to

This page describes how to integrate `gb-vwf` into your project.

## Download

First, download `vwf.asm`, and `make_font.py` if you intend to use the conversion script as described in [Fonts](Fonts).

Alternatively, you can import this repository as a Git submodule, which will make it easier to update gb-vwf if you wish to later on.

## Integration

I would advise creating a file like [example/vwf_config.asm](https://github.com/ISSOtm/gb-vwf/blob/master/example/vwf_config.asm) (which `INCLUDE`s `vwf.asm`), rather than editing `vwf.asm` by hand.
The less changes to `vwf.asm`, the easier it should be to update it.
If doing so, obviously, don't run `rgbasm` on both `vwf_config.asm` and `vwf.asm`—only the former.

`example/vwf_config.asm` is intended to provide an example of how to configure `gb-vwf`.

The following **must** be provided to `vwf.asm`:

- __A definition of the `lb` macro (for convenience)__.
  `gb-vwf` does *not* define this macro on its own, in case your own defines already provide it.
  If not, simply copy the definition from `example/vwf_config.asm`.
- __`SKIP_HELD_KEYS` and `SKIP_PRESSED_KEYS`__.
  A mask of keys that are accepted to advance past the `<WAITBTN>` control char: if either `[hHeldKeys] & SKIP_HELD_KEYS` or `[hPressedKeys] & SKIP_PRESSED_KEYS` is non-zero, then text printing will resume.
  If either of these constants is 0, then the respective label will not be used.
  💡 `vwf_config.asm` uses constants from `hardware.inc`, since those are typically used; but this is not required.
- __`hHeldKeys` and `hPressedKeys`__.
  These are the two labels that `gb-vwf` will read keys from, for `TextWaitButton`.
  The former should contain keys being currently held, and the latter keys that became pressed on this frame, though the engine **currently** does not make any distinction between the two.
  If you have different names for these variables, you can use [`EQUS`](https://rgbds.gbdev.io/docs/v0.4.2/rgbasm.5#EQUS) to "alias" them; see `vwf_config.asm` for an example.
- Charset definitions:
  - `NB_CHARSETS` specifies how many charsets will be available, which *only* determines the size of the charset pointer table.
  - `CHARSET_*` specifications, which are a little more tricky.
    First off, that `*` should be replaced with the charset's ID, which increments **in steps of 2**: `CHARSET_0`, `CHARSET_2`, `CHARSET_4`, and so on.
    (Thus, since `vwf_config.asm` has 10 charsets, it stops at 18, just before 20.)

    Each of those should be an `EQUS` containing the file name of the charset's font.
    (For more information on how to generate font files, see [Fonts](Fonts) or [Font data](Font-data).)

The following options are supported by defining their respective symbols (their type and value are ignored):

Option               | Symbol                 | Description when enabled (= symbol was defined)
---------------------+------------------------+------------
Control char symbols | `EXPORT_CONTROL_CHARS` | For each control character, `vwf.asm` will [export](https://rgbds.gbdev.io/docs/v0.4.2/rgbasm.5#Exporting_and_importing_symbols) a symbol with its value. For example, the control char `SET_COLOR` exports the symbol `TEXT_SET_COLOR`.
Charmap output       | `PRINT_CHARMAP`        | This will make `vwf.asm` *print* [`charmap`](https://rgbds.gbdev.io/docs/v0.4.2/rgbasm.5#Character_maps) directives. These allow using the control characters directly in strings; for example, the control char `SYNC` can be written as `<SYNC>`. See `Text:` in `example/main.asm` for an usage example.

## Customization

### `ld b, b` snips

TODO

### Control chars

TODO
