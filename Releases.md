# Releases

Newest first. "Format" says whether the `.arc` format changed; it never has: FreeArc-ex writes
FreeArc 0.67.1's format.

| version | date | what changed | format |
|---|---|---|---|
| [0.1.0-pre](https://github.com/YadeWira/FreeArc-ex/releases/tag/v0.1.0-pre) | 2026-10-21 | First pre-release: Windows x64 installer (Inno Setup 7.1.0) with the console archiver (`a u f d l lb t x r`), FreeArc's codecs, encryption, recovery record | unchanged |

Since 0.1.0-pre, on `main`:

- an update that fails or is cancelled no longer damages the archive (COMPAT #1);
- presets, file-type detection and solid blocks give the same blocks and methods as `arc.exe`
  (including the 1/2/3+ CPU variants, `-mt`, `-m$type=`, `-ma`); `arc.groups` and `arc.ini` are read
  from FreeArc's places, not the current directory; GRZip no longer crashes on 64-bit;
- file masks (`*`, `?`) and `-r` in `a`/`u`/`f`, which also makes `arc-ex a x.arc *` work on Windows.
