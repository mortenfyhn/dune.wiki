Welcome to Morten's smaller DUNE wiki!

# Building
1. Clone this repo somewhere.
2. Create a build directory somewhere.
3. Run `cmake <path to dune>` from the build dir.
    * Add `-G Ninja` if you want to use [Ninja](https://ninja-build.org/) (it's a bit faster).
    * Add `-DTESTS=1` if you want to build the tests as well.
    * Add `-DDEBUG=1` if you want to build with debug symbols.
    * Add `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON` to create a `compile_commands.json` file for e.g. `clang-tidy`.
4. Build by runnig `make` (or `ninja`) from the build dir.
