# Installing

## Windows

Windows 7 SP1 or newer, 64-bit. Download `FreeArc-ex-0.1.0-pre-setup.exe` from the
[0.1.0-pre release](https://github.com/YadeWira/FreeArc-ex/releases/tag/v0.1.0-pre) and run it.
The installer is built with Inno Setup 7.1.0 and offers a classic wizard.

| installed | what it is |
|---|---|
| `arc-ex.exe` | the console archiver |
| `arc.groups` | file classes used by the `-m` presets (text, executables, ...) |
| `README`, `LICENSE`, `PRERELEASE.txt` | documentation |

Options during install: add the install folder to `PATH`, and a desktop shortcut. The GTK3 GUI is
not in the Windows installer yet (it needs a Windows build of gtkmm). After installing, check it
responds:

    arc-ex --version

There is no 32-bit installer yet; the 32-bit `arc-ex.exe` is built by the matrix (see
[[Building]]).

## Linux

There are no Linux release archives yet: build from source (see [[Building]]). The result is a
single `arc-ex` binary.

## Where `arc.groups` and `arc.ini` are read from

Where FreeArc 0.67.1 reads them: first the personal folder (`%APPDATA%\FreeArc` on Windows,
`~/.FreeArc` elsewhere), then the program's folder on Windows or `/etc/FreeArc` on Unix (on Unix the
program's folder is also tried last). `arc.ini` stands for every `arc*.ini` found there; `-cfg<FILE>`
names another one and `-cfg-` reads none. The current directory is not searched.

The Windows installer puts `arc.groups` next to `arc-ex.exe`, and a build from source copies it
next to the binary, so nothing needs setting up. Without `arc.groups` the presets still work and the
archive is valid, but files are typed by content detection only.

`arc.*.lua` event scripts are still read from the current directory: a known gap (see
[[Known gaps|Safety-and-robustness#known-gaps]]).

## Checking a download

The release page lists each file's size; a `SHA256SUMS` file will come with the first non-pre
release.
