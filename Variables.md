Only variables that are exported by default are documented here.
They should be considered to form the engine's "public API" so to speak.

Other variables are documented in [the engine internals](Internal-variables).

## `wNbPixelsDrawn`

How many pixel columns of the tile buffer have been drawn for now.

This must be set to 0 before the first call to `SetupVWFEngine`.

TODO
