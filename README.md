SLRE: Super Light Regular Expression library
============================================

Documentation and API reference are at
[docs.cesanta.com/slre](https://docs.cesanta.com/slre)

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

Contributions
-------------

To submit contributions, sign
[Cesanta CLA](https://docs.cesanta.com/contributors_la.shtml)
and send GitHub pull request.

Licensing
---------

SLRE is released under commercial and
[GNU GPL v.2](http://www.gnu.org/licenses/old-licenses/gpl-2.0.html)
open source licenses.

Commercial Projects:
Once your project becomes commercialised GPLv2 licensing dictates that you need to either open your source fully or purchase a commercial license. Cesanta offer full, royalty-free commercial licenses without any GPL restrictions. If your needs require a custom license, we’d be happy to work on a solution with you. [Contact us for pricing.](https://www.cesanta.com/contact)
