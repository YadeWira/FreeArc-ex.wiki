# Compression levels

`-m0`…`-m9` (and `-m1x`…`-m9x`) are FreeArc's presets, resolved exactly as `arc.exe` 0.67.1
resolves them: the built-in definition table copied verbatim from FreeArc's `Compression.hs`, with
the methods of an `arc.ini` ahead of it. Without `-m` the preset is `-m4`. Ratio and speed per level:
[[Benchmarks]].

Verified: for every level, `arc-ex` writes the same solid blocks with the same method chains as
`arc.exe` (test `preset_parity`, a 55-file sample of the corpus, and real Windows 10).

## How a file gets its method

1. **`arc.groups`** gives each file a type by its name: `$text`, `$exe`, `$obj`, `$wav`, `$bmp`,
   `$compressed`, … Unmatched files take the `$default` type (binary).
2. **Content detection** (`-ma`) samples the files and can move them to `$text`, `$compressed`,
   `$wav` or `$bmp`. Its level is the preset digit unless `-ma<N>` is given; `-ma-` turns it off.
3. The preset gives a chain per type; a type with no chain of its own uses the default one.
4. Files are sorted as FreeArc sorts them and cut into **one solid block per chain**, split again
   where a codec has a block size. Dictionaries are limited to the block, so small inputs never ask
   for the full memory.

## The number of CPUs changes the preset

Like `arc.exe`, the definitions have alternatives for 1, 2 and 3+ CPUs. The count is the number of
hardware threads, or `-mt<N>`. With 3 or more, the chains use `4x4` (FreeArc's multi-threaded
wrapper; in FreeArc-ex it still runs on one thread, see [[Benchmarks]]) and the lighter text methods; with one, plain `tor`/`lzma` and heavier text methods. So the
same command can give a different archive on a different machine, exactly as with `arc.exe`; use
`-mt1` (or an explicit method) for reproducible output.

## What each preset uses (3 or more CPUs)

`rep` parameters are abbreviated; `lt` shows the full chain stored in an archive.

| preset | default (binary, `$exe`) | `$text` | `$compressed` | `$wav` / `$bmp` |
|---|---|---|---|---|
| `-m0` | `storing` | idem | idem | idem |
| `-m1` | `rep` + `4x4:tor:3` | default | `rep` | default |
| `-m2` | `rep` + `exe` + `4x4:tor:5` | `grzip:m4` | `rep` + `4x4:tor:3` | `tta:m1` / `mm+grzip` |
| `-m3` | `rep` + `exe` + `delta` + `4x4:lzma:96mb:fast` | `grzip:m2` | `rep` + `4x4:tor:3` | `tta` / `mm+grzip` |
| `-m4` | `rep` + `exe` + `delta` + `4x4:lzma:96mb:normal` | `grzip:m1` | `rep` + `4x4:tor:c3` | `tta` / `mm+grzip` |
| `-m5` | as `-m4` with `lzma:…:32:mc32` | `dict` + `lzp` + `4x4:ppmd:8:96m` | default | `tta` / `mm+grzip` |
| `-m6` | `rep:256m` + `exe` + `delta` + `lzma:32m:max` | `dict` + `lzp` + `ppmd:16:384m` | default | `tta` / `mm+grzip` |
| `-m7` | as `-m6` with `rep:512m`, `lzma:64m` | as `-m6` | default | as `-m6` |
| `-m8` | as `-m6` with `rep:1024m`, `lzma:128m` | as `-m6` | default | as `-m6` |
| `-m9`, `-mx` | as `-m6` with `rep:2040m`, `lzma:254m` | as `-m6` | default | as `-m6` |

`$obj` files use the default chain without `exe`. `exe` is FreeArc's x86 filter; it leaves non-x86
data alone.

**With one CPU** the chains drop `4x4`: `-m1` is `rep` + `tor:4` (and stores `$compressed` files),
`-m2` uses `tor:6`, and text is stronger: `-m3` `dict` + `lzp` + `grzip`, `-m4` `dict` + `lzp` +
`ppmd:8:96m`, `-m5` `ppmd:12:192m`. **With two**, binary chains are as with one CPU but `-m1` keeps
`4x4:tor:3`, and text follows the 3+ table. `-m6` and up are the same for any count.

**`x` variants** (`-m1x`…`-m9x`) compress text with `tor`/`lzma` instead of `grzip`/`ppmd` (from `-m3x`
with `dict` in front: `-m4x` text is `dict` + `4x4:lzma:96mb:normal`) and, from `-m2x` up, drop `rep` except
for `$compressed` files (`-m5x` default: `exe+delta+4x4:lzma:96mb:normal:32`).

## Explicit methods

Any FreeArc method or chain can be given instead of a preset: `-mlzma:16mb`, `-mrep:96m+lzma`,
`-mexe+lzma`, `-mppmd:8:32mb`, `-m4x4+lzma`, and per type with `-m$text=ppmd:8:96m`. Codecs available:
`storing`, `lzma`, `rep`, `4x4`, `tor`, `dict`, `lzp`, `grzip`, `tta`, `mm`, `delta`, `exe`,
`dispack`, `ppmd`. `lz4` is rejected for now (see
[[Compatibility and format|Compatibility-and-format]]).

## Configuration files

`arc.groups` and `arc*.ini` are read from where FreeArc reads them: the personal folder first
(`%APPDATA%\FreeArc` on Windows, `~/.FreeArc` elsewhere), then the program's folder on Windows or
`/etc/FreeArc` on Unix; on Unix the program's folder is searched last too. The Windows installer
puts `arc.groups` next to `arc-ex.exe`, and a build from source copies it next to the binary.
Without `arc.groups`, every file is binary unless content detection says otherwise. `-cfg<FILE>` picks another
ini, `-cfg-` reads none.

## Memory

The high presets need the memory of their dictionaries: `-m9` up to about 2 GB for `rep` plus
`lzma:254m` when the input is that large. Decompression needs much less, except for `ppmd`, which is
symmetric: text compressed with `ppmd:16:384m` (`-m6` and up) needs 384 MB to extract.
