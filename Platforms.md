# Platforms

| system | architecture | minimum | how it is tested |
|---|---|---|---|
| Linux | x86_64 | Debian 12/13 glibc | full test suite, plus the `arc.exe` oracle under wine |
| Linux | i686 | idem | full test suite (multilib) |
| Linux | ARM64 (aarch64) | idem | full test suite under `qemu-user` |
| Windows | x64 | Windows 7 SP1 | test suite under wine; real Windows 10 VM (create, update, delete, test) |
| Windows | x86 | Windows 7 SP1 | test suite under wine |

There is **no GitHub CI** yet: the five targets are built and tested locally with
`scripts/build-matrix.sh` before each commit that touches the engine. macOS is not supported yet;
it is one of the targets the c-ex family asks for, and comes with the CI.

`qemu-user` only shows that the ARM64 binary works; it does not measure speed.

Not promised: Windows XP/Vista, and Linux with a glibc older than Debian 12.

The GTK3 GUI builds natively on Linux; a Windows build needs MSYS2 with gtkmm and is not done yet.
