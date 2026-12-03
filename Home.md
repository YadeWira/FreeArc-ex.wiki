# FreeArc-ex

FreeArc-ex is a maintained line of **FreeArc 0.67.1**, the `.arc` archiver by Bulat Ziganshin. It
keeps the `.arc` format, the command line and FreeArc's own codecs, and makes them build and run on
current systems: Linux x86_64, i686 and ARM64, Windows x64 and x86.

    arc-ex a backup.arc docs/        # create
    arc-ex x backup.arc              # extract

**Compatibility promise.** Every `.arc` written with the codecs and container features FreeArc-ex
supports, by FreeArc 0.67.1 or any FreeArc-ex version, still opens (not yet: `lz4`, SFX,
multi-volume), and what FreeArc-ex writes opens in the original `arc.exe` 0.67.1. Both directions
are checked against `arc.exe` itself (see [[Compatibility and format|Compatibility-and-format]]).

**Integrity.** Every file carries a CRC-32 that `t` and `x` check; the optional recovery record
(`-rr`) lets `r` rebuild damaged sectors. Archives are written to a temporary file and renamed into
place, so a failed update never damages the original.

**How much it compresses.** About the same as FreeArc 0.67.1, because the codecs are the same: see
[[Benchmarks]] for `-m1`…`-m9` on enwik8 and a mixed sample, next to `arc.exe`.

Status: **0.1.0 pre-release**. The console archiver covers the core workflow; the GTK3 GUI runs on
Linux; SFX modules, the Explorer extension and multi-volume archives are not done yet.

## The c-ex family

FreeArc-ex belongs to the c-ex family of maintained compressors, which share this wiki layout:
bcm-ex, heatshrink-ex, lizard-ex, lz5-ex, lzham-ex, lzfse-ex, ultra-fast-lzma2 and FreeArc-ex.
FreeArc-ex is the only archiver among them.

## Pages

| page | what it covers |
|---|---|
| [[Installing]] | the Windows installer, building on Linux |
| [[Using arc-ex|Using-arc-ex]] | commands, options, exit codes |
| [[Compression levels|Compression-levels]] | `-m0`…`-m9`, file classes, explicit methods |
| [[Compatibility and format|Compatibility-and-format]] | what is kept from 0.67.1 and how it is verified |
| [[Benchmarks]] | ratio and speed, with the commands used |
| [[Safety and robustness|Safety-and-robustness]] | atomic writes, CRCs, recovery record, known open bugs |
| [[Platforms]] | targets and how each is tested |
| [[Building]] | toolchains and the build matrix |
| [[Testing]] | the test suite and the oracle |
| [[Source layout|Source-layout]] | where things live in the repository |
| [[Releases]] | versions, newest first |
| [[FAQ]] | common questions, and how to report a bug |
