# Migrating from FreeArc 0.67

- **Archives**: nothing to convert. Existing `.arc` files open as they are, and new ones open in
  FreeArc 0.67.1.
- **Command name**: the console program is `arc-ex` (`arc-ex.exe` on Windows) instead of `arc`.
  Commands and options are the same: replace the program name in scripts.
- **Exit codes**: the same (0, 1, 2, 21).
- **`arc.groups` and `arc.ini`**: read from the same places as before (personal folder, then the
  program's folder or `/etc/FreeArc`); copy yours there. `arc.*.lua` scripts are read from the
  current directory for now.
- **Presets**: the same definitions, including the 1/2/3+ CPU variants; archives made with the same
  preset have the same blocks and methods as those of `arc.exe`.
- **What is missing**: SFX modules, `unarc.dll`, the Explorer extension, multi-volume archives,
  `lz4`, and reading `.7z`/`.zip`/`.rar`. Keep FreeArc 0.67 around if you need those.
- **What behaves better**: a failed update keeps your archive; PPMd works on 64-bit.
