# Using arc-ex

    arc-ex command [options...] archive [files...]

The commands and options are those of `arc.exe` 0.67.1, with the same meaning. This page lists what
FreeArc-ex implements on `main` (0.1.0-pre plus the changes in [[Releases]]); anything else from
0.67.1 is not there yet.

## Commands

| command | what it does |
|---|---|
| `a ARC [FILES...]` | add files and directories to a new or existing archive |
| `u ARC [FILES...]` | add new files and replace the ones that changed (size or date) |
| `f ARC [FILES...]` | replace changed files only; never adds new entries |
| `d ARC NAMES...` | delete entries by name, base name or wildcard |
| `l ARC` | list contents with sizes and dates |
| `lb ARC` | bare list: one name per line |
| `lt ARC` | technical list: control and data blocks with positions, sizes and methods |
| `t ARC` | test: decompress everything and check every file's CRC-32; writes nothing |
| `x ARC [NAMES...]` | extract with paths; with names or wildcards, only those |
| `r ARC [OUT]` | repair with the recovery record; writes `fixed.ARC` unless `OUT` is given |
| `-V`, `--version` | version |
| `-h`, `--help` | usage |

## Files

`FILES` for `a`, `u` and `f` work as in `arc.exe`:

- a folder is added whole, with its subfolders;
- otherwise the last part of the name is a mask with `*` and `?` over its folder (`docs/*.txt`);
  the folder part is taken literally;
- `-r` searches the subfolders too: `-r '*.txt'` takes every `.txt` below the current folder, and
  `-r '*'` everything, folders included; `*` without `-r` takes only the files of the folder;
- no `FILES` means `*`;
- masks ignore case on Windows and respect it elsewhere.

On Linux and macOS quote masks you want `arc-ex` to expand (`'*.txt'`), or the shell expands them
first, without `-r`. A name that does not exist is an error (`arc.exe` skipped it silently). If
nothing matches, nothing is written and the exit code is 1.

Updates (`u`, `f`, `d`) copy untouched solid blocks verbatim and recompress only the blocks whose
files changed, so updating a large archive is cheap.

## Options

| option | commands | meaning |
|---|---|---|
| `-m0`…`-m9`, `-mx` | a/u/f | preset; default `-m4` (see [[Compression levels|Compression-levels]]) |
| `-mMETHOD` | a/u/f | explicit method or chain: `-mlzma:16mb`, `-mrep:96m+lzma` |
| `-r` | a/u/f | also search subfolders for the masks in `FILES` |
| `-mt<N>` | a/u/f | the CPU count that picks the 1/2/3+ CPU variant of the preset (the codecs run on one thread for now) |
| `-m$TYPE=METHOD` | a/u/f | method for one file type: `-m$text=ppmd:8:96m` |
| `-ma`, `-ma<N>`, `-ma-` | a/u/f | content detection: level from the preset, level `N`, or off |
| `-dmMETHOD` | a/u/f | method for the directory block |
| `-s`, `-s-`, `-sNf`, `-sSIZE`, `-se` | a/u/f | solid blocks: all, one per file, N files, by size, by extension; combinable (`-se10f1m`) |
| `-pPASSWORD` | all | encrypt data / decrypt |
| `-hpPASSWORD` | all | encrypt data and directory (listing needs the password) |
| `-rr[SIZE]` | a/u/f | add a recovery record (`-rr4%`, `-rr1m`, `-rr8*4096`, ...) |
| `-epN` | a/u/f | path mode (store full/relative/no paths) |
| `-apPATH` | a/u/f | store files under `PATH` inside the archive |
| `-ae` | a/u/f | encryption algorithm (AES, Blowfish, Serpent, Twofish) |
| `-cfgFILE`, `-cfg-` | a/u/f | read method definitions from `FILE` instead of `arc*.ini`; `-cfg-`: none |
| `-dpDIR` | x | extract into `DIR` |
| `-ad` | x | extract into a directory named after the archive |
| `-o+`, `-y` / `-o-` | x | overwrite existing files / never overwrite |
| `-xMASK` | x, t | exclude names matching `MASK` |
| `-di`, `--no-progress` | a/u/f | no progress output |

## Exit codes

The codes of `arc.exe` 0.67.1:

| code | meaning |
|---|---|
| 0 | success |
| 1 | warnings: the command ran but something was not done (e.g. `r` found no damaged sector) |
| 2 | fatal error: usage error, archive missing or unreadable, a CRC failure, a write error |
| 21 | wrong password |

## Event scripts

`arc.*.lua` files in the current directory are run on FreeArc's events (ProgramStart/Done,
CommandStart/Done, ArchiveStart/Done, Error, Warning), with Lua 5.1, as in 0.67.1.

## Examples

    arc-ex a -m5 -s -rr4% docs.arc docs/     # strong preset, solid, 4% recovery record
    arc-ex a -hpsecret private.arc notes/    # encrypted data and directory
    arc-ex u docs.arc docs/                  # add new and changed files
    arc-ex a -r src.arc '*.c' '*.h'          # every .c and .h below the current folder
    arc-ex x docs.arc -dpout -o- '*.txt'     # extract the .txt files into out/, keep existing
    arc-ex t docs.arc                        # check every CRC
    arc-ex r docs.arc                        # repair -> fixed.docs.arc
