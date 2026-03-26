SLRE: Super Light Regular Expression library (Fork)
===================================================

This repository is a fork of the original SLRE library.

Original repository:
[github.com/cesanta/slre](https://github.com/cesanta/slre)

Documentation and API reference are available in this repository:
[docs/intro.md](docs/intro.md)

Build and Test
--------------

Example with CMake and GCC:

```sh
cmake -S . -B build -G "MinGW Makefiles" -DCMAKE_C_COMPILER=gcc
cmake --build build
ctest --test-dir build --output-on-failure
```

Or use the presets from `CMakePresets.json`:

```sh
cmake --preset mingw-gcc-debug
cmake --build --preset mingw-gcc-debug
ctest --preset mingw-gcc-debug
```

The unit test executable is built as `slre_unit_test` and can be run directly
from the build directory.

Licensing
---------

This fork keeps the upstream license notices intact.
See [LICENSE](LICENSE) for the applicable terms.
