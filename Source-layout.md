# Source layout

| path | what it holds |
|---|---|
| `src/core/` | the `.arc` engine (C++20): reading (`arc.cpp`, memory-mapped), writing (`arc_writer.cpp`), updates (`update.cpp`), presets (`preset.cpp`), encryption (`crypto.cpp`), recovery and repair (`repair.cpp`), atomic writes (`atomic_file.cpp`), Lua events (`lua.cpp`), operations shared by CLI and GUI (`ops.cpp`) |
| `src/codecs/` | FreeArc 0.67's codecs, unmodified, built as one library |
| `src/cli/` | `arc-ex`, the console archiver |
| `src/gui/` | `freearc-ex`, the GTK3 GUI (gtkmm 3.24) |
| `src/lua/` | embedded Lua 5.1 |
| `src/unarc/` | SFX modules, `unarc.dll` and 7z-unarc (Windows; not built yet) |
| `src/shellext/` | Explorer COM extension (Windows; not built yet) |
| `legacy/` | the original FreeArc 0.67 sources: the Haskell reference, never compiled, never modified |
| `data/` | `arc.groups` (file classes) |
| `cmake/toolchains/` | the five toolchains |
| `scripts/` | build matrix, oracle check, Windows packaging |
| `packaging/windows/` | Inno Setup 7.1.0 script and branding |
| `tests/unit/`, `tests/integration/` | the ctest suite |
| `tests/fixtures/` | archives written by `arc.exe` 0.67.1 |
| `tests/compat/` | differential harness against `arc.exe` (from PArc) |
| `docs/` | plan, ADRs, compatibility, findings, format specification, build and installer notes |
