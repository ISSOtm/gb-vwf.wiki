# How-to

This page describes how to integrate `gb-vwf` into your project.

## Download

First, download `vwf.asm`.
For the font encoder, you can either:
- Build it yourself by [installing Rust](//rust-lang.org) and running `cargo build --release` in the `font_encoder` directory,
- Or download a pre-built binary from [the releases page](//github.com/ISSOtm/gb-vwf/releases).

## Integration

There are three parts to using gb-vwf.

## Global init

The following should be performed just once, when the game starts.
If you forget to, your emulator should throw “reading unintialised RAM” errors at you.

- `wNbPixelsDrawn` should be set to 0.

## Setting up printing of a new string

The function of interest is `SetupVWFEngine`.
This function wants the full pointer to the string (bank in `b`, address in `hl`), and a “continue” flag in `a`.

TODO: what vars should be set up before and after calling that

## Printing one character

TODO
