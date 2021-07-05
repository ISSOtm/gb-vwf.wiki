# Fonts

This page describes how to design suitable images for the provided [conversion script](https://github.com/ISSOtm/gb-vwf/blob/master/make_font.py). For a more low-level description of how fonts are stored, e.g. to let you write your own conversion scripts, please see [Font data](Font-data).

To help understand the description below, you can look at [one of the example fonts](https://github.com/ISSOtm/gb-vwf/blob/master/example/fonts/BaseSeven.png).

## Prerequisites

Glyphs are always 8 pixels tall, but their width can vary between 0 and 8 pixels inclusive.

Fonts in `gb-vwf` are 1bpp, meaning they are essentially black & white: a given pixel is printed, or it isn't. This is why the output color can be changed.

However, 3 colors are used, not just 2: this is because the width of glyphs has to be specified somehow!

## Top line

To be flexible, the conversion script allows the image itself to specify those 3 colors. The topmost row of pixels is used for this purpose: its first three pixels specify the white, black, and "transparent" colors respectively. The rest of that row is irrelevant, and never considered for anything.

## Glyphs

TODO
