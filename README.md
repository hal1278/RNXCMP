# RNXCMP

This is an unofficial repository based on RNXCMP version 4.2.0, originally developed by Y. Hatanaka at the Geospatial Information Authority of Japan (GSI).

This repository contains bug fixes by hal1278 and is not maintained or endorsed by GSI.

## Upstream

https://terras.gsi.go.jp/ja/crx2rnx.html

The unmodified upstream RNXCMP 4.2.0 source tree is tagged as `upstream/v4.2.0`.

## Bug Fixes Applied

Compared to `upstream/v4.2.0`, this repository fixes undefined behavior issues without changing the CRINEX format specification:

1. **Uninitialized `picosec` / `oldpsec` buffers** (`source/crx2rnx.c`, `source/rnx2crx.c`):
   Initialize `picosec`, `str_picosec`, `oldpsec`, `newpsec`, and `buf_psec` so that RINEX 4.02 / CRINEX 3.1 processing does not read uninitialized stack memory.
2. **Buffer underflow on empty lines** (`source/crx2rnx.c`, `source/rnx2crx.c`):
   Check pointer bounds before dereferencing `*(p - 1)` in `CHOP_CR`, `CHOP_BLANK`, `read_chk_line`, and `get_next_epoch` (space-only lines are now trimmed to empty strings rather than leaving a single space).
3. **Overlapping `strncpy` in `read_clock`** (`source/rnx2crx.c`):
   Use `memmove` instead of `strncpy` when shifting overlapping clock offset digits.

## Known Upstream Issues (Not Modified Here)

The following RNXCMP 4.2.0 issues involve CRINEX 3.1 format compatibility or upstream specification decisions and are intentionally left unchanged to preserve compatibility with official binaries:

- **Ambiguity between absent picoseconds and unchanged picoseconds**: In CRINEX 3.1, an epoch without a picosecond field and an epoch with the same picosecond value as the previous epoch produce identical output in `rnx2crx`, causing `crx2rnx` to retain the previous epoch's picosecond value on epochs that had none.
- **Picosecond state across arc resets**: Re-initializing arcs (e.g., `rnx2crx -e` / `crx2rnx -s`) does not reset picosecond state on both encoder and decoder.
- **Silent warning on unparseable picoseconds**: `rnx2crx` sets `EXIT_WARNING` without printing a diagnostic message when `read_picosec` fails.

## Reference

Hatanaka, Y. (2008). A Compression Format and Tools for GNSS Observation Data. Bulletin of the Geospatial Information Authority of Japan, 55, 21–30.
(Available at https://www.gsi.go.jp/ENGLISH/Bulletin55.html)

## License

The original RNXCMP software is subject to the license terms provided in [`docs/LICENSE.txt`](docs/LICENSE.txt).
