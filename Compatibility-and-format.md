# Compatibility and format

## The promise

**Every `.arc` written with the codecs and container features FreeArc-ex supports, by FreeArc
0.67.1 or any FreeArc-ex version, still opens.** Not read yet: the `lz4` codec, SFX modules and
multi-volume archives (see [`docs/COMPAT.md`](https://github.com/YadeWira/FreeArc-ex/blob/main/docs/COMPAT.md)). What FreeArc-ex
writes is listed, tested and extracted by `arc.exe` 0.67.1. The command line keeps 0.67.1's
options, meaning and exit codes.

## How it is verified

Against the original binary, never against our own expectations (ADR
[0002](https://github.com/YadeWira/FreeArc-ex/blob/main/docs/adr/0002-compatibility-oracle.md)):

| check | what is compared |
|---|---|
| ours → `arc.exe` | archives written by `arc-ex` are listed, tested and extracted by `arc.exe` 0.67.1 under wine |
| `arc.exe` → ours | archives written by `arc.exe` are read by `arc-ex` with an identical extracted tree (hashes, dates) |
| structure | block types, methods, sizes and file counts match `arc.exe` for the same options (`-s`, updates) |
| encryption | `-p` and `-hp` archives decrypt in both directions |
| recovery | `arc.exe` reads, tests and repairs with a record written by `arc-ex` |

The oracle is `Arc.exe` 0.67.1 (March 07 2021, krinkels.org build) with `unarc` 0.67 as the
extraction authority; their sha256 are in
[`docs/COMPAT.md`](https://github.com/YadeWira/FreeArc-ex/blob/main/docs/COMPAT.md).

## What is supported

| area | state |
|---|---|
| Codecs | `storing`, `lzma`, `rep`, `4x4`, `tor`, `dict`, `lzp`, `grzip`, `tta`, `mm`, `delta`, `exe`, `dispack`, `ppmd`, in any chain |
| Presets | `-m0`…`-m9`, file classes from `arc.groups`, `arc.ini` method definitions |
| Solid blocks | `-s` grammar, same block structure as `arc.exe` for the tested options |
| Encryption | AES (default), Blowfish, Serpent, Twofish; data (`-p`) and header (`-hp`) |
| Recovery | `-rr` write, `r` repair |
| Updates | `u`, `f`, `d`, reusing untouched blocks |

## Not yet

| area | why |
|---|---|
| `lz4` | the 2012 codec rejects real blocks (error -7); the 1.10 decoder comes with the library update |
| SFX modules, `unarc.dll`, Explorer extension | milestone M6, Windows only |
| Multi-volume archives | not started |
| Reading `.7z`, `.zip`, `.rar` | not started |

## Byte equality

An archive written by `arc-ex` is not byte-identical to one written by `arc.exe` with the same
options: the format allows any valid stream, and what is required is that the structure matches and
each side reads the other. The codecs themselves are FreeArc's, unmodified.

## The format

The `.arc` layout (blocks, descriptors, footer, directory, encryption, recovery record) is written up
in [`docs/format/ARC-FORMAT.md`](https://github.com/YadeWira/FreeArc-ex/blob/main/docs/format/ARC-FORMAT.md).
`.parc` (PArc's format) is a different project and out of scope.
