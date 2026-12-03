# Safety and robustness

## What protects your data

| case | what happens | how it is tested |
|---|---|---|
| Update fails halfway (disk full, write error) | the original `.arc` is untouched: the new archive is written to `ARC.fa-ex-<pid>-<n>.tmp` next to it, flushed (`fsync`/`FlushFileBuffers`) and renamed over it; on failure the temporary is removed | `tests/integration/atomic_update.sh` forces a write failure with a file-size limit |
| Ctrl+C or SIGTERM during a write | same: the original stays, the temporary is removed by the signal handler (console handler on Windows) | |
| Crash, `kill -9` or power loss during a write | the original stays; the temporary `ARC.fa-ex-<pid>-<n>.tmp` may be left next to it and can be deleted (there is no `--clean-temps` yet) | |
| Damaged data | `t` and `x` check every file's CRC-32 and name the files that fail | `tests/integration/recovery.sh` damages a sector and expects `t` to fail |
| Damaged archive with a recovery record | `r` rebuilds damaged sectors from the rotating-XOR parity (`-rr`) | `tests/integration/recovery.sh`, also against `arc.exe` |
| Wrong password | detected from the stored check code before decrypting; exit code 21 | `tests/integration/cli.sh` |
| Archive is a symlink | the target is rewritten and the link kept | `atomic_update.sh` |
| Archive permissions | kept across updates (Linux) | `atomic_update.sh` |

FreeArc 0.67 truncated the archive in place during an update, so a cancelled update destroyed it
(bug #1 in [`docs/COMPAT.md`](https://github.com/YadeWira/FreeArc-ex/blob/main/docs/COMPAT.md)).

## What it does not do

- **Authenticate.** Encryption hides the contents; it does not prove who wrote the archive or that
  it was not replaced.
- **Repair without a recovery record.** Without `-rr`, a damaged block is reported, not rebuilt.
- **Fuzzing and sanitizers** are not part of the test suite yet. A randomized differential update
  test against `arc.exe` exists (`tests/compat/vendor/fuzz_update.py`, from PArc) but is not adapted
  to `arc-ex` yet.

## Known gaps

Open bugs inherited from 0.67, each fixed with its test when it lands:

| problem | severity |
|---|---|
| Paths over 260 characters skipped silently on Windows (and still deleted with `-d`) | high |
| LZ4 from 2012 with CVE-2014-4611 (`lz4` is rejected for now, so not reachable) | high |
| `arc a a.log new.arc` (swapped arguments) deletes `a.log` | high |
| Dates after 2038 and before 1970 stored incorrectly | medium |
| No system RNG on Windows for salts and IVs | medium |
| On a CRC failure the extracted file is left in place, truncated | medium |

And in FreeArc-ex itself: the codecs run on one thread (`arc.exe` uses every CPU, limiting
threads to the memory available), so compression and extraction are slower than `arc.exe` on
multi-core machines; `arc.*.lua` event scripts are only looked for in the current directory,
not in the places `arc.groups` and `arc.ini` are read from (see [[Installing]]).

## Reporting a bug

See the [[FAQ]].
