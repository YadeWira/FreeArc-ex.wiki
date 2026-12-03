# Testing

    (cd build/linux-x64 && ctest --output-on-failure)

Passed means every registered test passes on all five targets (`scripts/build-matrix.sh` runs them,
cross targets under `qemu-aarch64` and `wine`). Tests that need the oracle register only when wine
and `Arc.exe` are present.

## The suite

| test | what it checks |
|---|---|
| `crc32`, `vint`, `format`, `preset` | unit tests: CRC, variable-length integers, block layout, preset resolution |
| `cli_version`, `fixture_list` | the binary answers; an `arc.exe` fixture lists correctly |
| `test_*`, `extract_*`, `chain_decode`, `ppmd_decode` | archives written by `arc.exe` 0.67.1 test and extract to the original tree |
| `create_*`, `create_ppmd` | round trip of archives we write, per method |
| `oracle_reads_ours_*` | `arc.exe` lists, tests and extracts what `arc-ex` wrote |
| `update_*`, `block_reuse`, `update_parity` | `u`/`f`/`d`, reuse of untouched blocks, same block structure as `arc.exe` |
| `solid_blocks` | `-s` grouping matches `arc.exe` |
| `crypt` | `-p`/`-hp` in both directions, every cipher |
| `recovery` | `-rr` and `r`, also checked by `arc.exe` |
| `cli_features` | masks, `-x`, overwrite policy, `-dm`, exit codes |
| `lua_events` | `arc.*.lua` event hooks |
| `lz4_rejected` | `lz4` is refused with a clear error instead of writing a bad archive |
| `atomic_update` | a failed update keeps the original archive |

## The oracle

`Arc.exe` 0.67.1 under wine, with `unarc` 0.67 as the extraction authority:

    scripts/oracle-smoke.sh          # checks the oracle answers
    FA_ARC_ORACLE=/path/Arc.exe      # use another copy

## Inherited harness

`tests/compat/vendor/` holds the differential suite written by the PArc project (method
canonicalisation, block order, write/update matrices, randomized update fuzzing, container tests).
It is kept unmodified and adapted to `arc-ex` test by test; see
[`tests/compat/README.md`](https://github.com/YadeWira/FreeArc-ex/blob/main/tests/compat/README.md).

## Test data

Not versioned: `tests/corpus/make-corpus.sh` regenerates it.
