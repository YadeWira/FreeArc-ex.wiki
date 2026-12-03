# Building

Full reference: [`docs/BUILD.md`](https://github.com/YadeWira/FreeArc-ex/blob/main/docs/BUILD.md).

## Toolchain

CMake 3.25+, GNU Make or Ninja, a C++20 compiler (GCC 13+ or Clang 17+). On Debian 13:

    sudo apt install build-essential cmake                      # Linux x64
    sudo apt install g++-multilib                               # Linux i686
    sudo apt install g++-aarch64-linux-gnu qemu-user            # Linux ARM64
    sudo apt install g++-mingw-w64-i686 g++-mingw-w64-x86-64 wine   # Windows x86/x64

## One target

    cmake -S . -B build/linux-x64 -DCMAKE_TOOLCHAIN_FILE=cmake/toolchains/linux-x64.cmake -DCMAKE_BUILD_TYPE=Release
    cmake --build build/linux-x64 -j
    (cd build/linux-x64 && ctest --output-on-failure)

Targets: `linux-x64`, `linux-i686`, `linux-aarch64`, `mingw-x86`, `mingw-x64`. Cross builds run
their tests under `qemu-aarch64` or `wine`.

## All five

    scripts/build-matrix.sh              # all five, warnings as errors
    scripts/build-matrix.sh linux-x64    # one

## GUI

    sudo apt install libgtkmm-3.0-dev
    cmake -S . -B build/gui -DCMAKE_BUILD_TYPE=Release -DFA_BUILD_GUI=ON
    cmake --build build/gui -j
    ./build/gui/src/gui/freearc-ex archive.arc

## Windows installer

    scripts/package-windows.sh x64
    cd packaging/windows && wine "/path/to/Inno Setup 7/ISCC.exe" freearc-ex.iss

Details: [`docs/INSTALLER.md`](https://github.com/YadeWira/FreeArc-ex/blob/main/docs/INSTALLER.md).

## CMake options

| option | default | effect |
|---|---|---|
| `FA_BUILD_CLI` | ON | builds `arc-ex` |
| `FA_BUILD_GUI` | OFF | builds the GTK3 GUI |
| `FA_BUILD_TESTS` | ON | builds and registers the tests |
| `FA_WERROR` | OFF | warnings as errors (the matrix turns it on) |
