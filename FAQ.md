# FAQ

**Is it lossless?** Yes. Every file is stored with its CRC-32 and checked on `t` and `x`.

**Can FreeArc 0.67 open archives made by FreeArc-ex, and the other way round?** Yes, both ways; that
is checked against `arc.exe` 0.67.1 on every engine change. See
[[Compatibility and format|Compatibility-and-format]].

**Does it run on Linux?** Yes: x86_64, i686 and ARM64. Build from source for now
([[Building]]).

**Does it run on Windows XP?** Not promised: the minimum is Windows 7 SP1.

**macOS?** Not yet.

**Are archives byte-identical to FreeArc's?** No, and that is not required: the format allows any
valid stream. The structure (blocks, methods, file counts) is what has to match.

**Why does the same command give a different archive on another machine?** As in `arc.exe`, the
presets have variants for 1, 2 and 3+ CPUs (see [[Compression levels|Compression-levels]]). Use
`-mt1`, or an explicit method, for the same output everywhere.

**Why is it slower than `arc.exe` on some text?** Its codecs still run on one thread, and GRZip
(text at `-m2`…`-m4`) gains most from threads: 2 to 6 times slower there, similar or faster
elsewhere ([[Benchmarks]]).

**What happens with a damaged archive?** `t` names the files whose CRC fails. With a recovery record
(`-rr`), `r` repairs it; without one it cannot be repaired.

**Why is `lz4` refused?** The 2012 LZ4 inside FreeArc 0.67 rejects real blocks and has
CVE-2014-4611; the LZ4 1.10 decoder comes with the library update.

**Is there a GUI?** On Linux, yes (`freearc-ex`, GTK3). On Windows, not yet.

**Where do I report a bug, and what should I include?** Open an issue at
https://github.com/YadeWira/FreeArc-ex/issues with: the output of `arc-ex --version`, your system,
the exact command, what you expected and what happened, and if possible a small archive or the
files that reproduce it. If `arc.exe` 0.67.1 behaves differently on the same input, say so: that
is a compatibility bug.
