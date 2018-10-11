# Morten's single-page DUNE wiki

## Building
These instructions are written to set up the build the way I prefer.
1. Clone the repo somewhere.
2. Make a build directory somewhere.
3. In the build dir:
   - `ccmake <path to source> -GNinja` to use [Ninja](https://ninja-build.org/) instead of the default [Make](https://www.gnu.org/software/make/).
   - Hit `[c]` to configure.
   - Hit `[t]` to enter advanced mode.
   - Set `CMAKE_CXX_COMPILER` to `/usr/bin/clang++-5.0` to compile with clang.
   - Hit `[c]` to configure again.
   - Set `CMAKE_CXX_FLAGS` to `-fdiagnostics-color=always` to get colorized compilation output with clang.
   - Enable `CMAKE_EXPORT_COMPILE_COMMANDS` to generate a `compile_commands.json` file for `clang-tidy`.
   - Enable `DEBUG` if you want to build with debug symbols.
   - Enable `TESTS` if you want to build tests.
   - Enable `PROFILE` if you want to build with gprof profiling information.
   - Hit `[c]` to configure again.
   - Hit `[g]` to generate and exit `ccmake`.
   - Run `ninja` to build.

## Static analysis
1. Install [clang-tidy](http://clang.llvm.org/extra/clang-tidy/): `sudo apt install clang-tidy`.
    * For a newer version try e.g. `sudo apt install clang-tidy-5.0`.
1. Make sure `CMAKE_EXPORT_COMPILE_COMMANDS` is enabled (see above).
2. Build the project.
3. Lint entire project: `run-clang-tidy.py` (or whatever version is installed) in the build dir. (You may need to `sudo apt install python-yaml`.)
5. Lint specific files: `clang-tidy -p <path to build dir> <files>` in the source dir (make sure not to have any code changes since last build).

## Automatic formatting
1. Install [clang-format](https://clang.llvm.org/docs/ClangFormat.html): `sudo apt install clang-format`.
    * For a newer version try e.g. `sudo apt install clang-format-5.0`.
2. Integrate it with your editor.
    * For Sublime Text, [this package](https://packagecontrol.io/packages/Clang%20Format) and [this config file](https://github.com/mortenfyhn/dotfiles/blob/master/sublime/clang_format_custom.sublime-settings) might be useful.
3. [Optional] Add a `.clang-format` file to the repo itself. The one below is pretty similar to the [DUNE style guide](https://github.com/LSTS/dune/wiki/Style-Guide).
```yaml
---
BasedOnStyle:  LLVM
AllowShortFunctionsOnASingleLine: Inline
AlwaysBreakAfterReturnType: AllDefinitions
BinPackArguments: false
BinPackParameters: false
BreakBeforeBraces: Allman
BreakConstructorInitializers: AfterColon
ColumnLimit: 80
ConstructorInitializerIndentWidth: 2
Cpp11BracedListStyle: false
IndentCaseLabels: true
NamespaceIndentation: All
PointerAlignment: Left
SpacesBeforeTrailingComments: 2
...
```

## Profiling with Valgrind
1. `sudo apt install valgrind`
2. `sudo apt install kcachegrind`
3. Profile the code by running it with `valgrind --tool=callgrind ./dune <arguments>`.
4. Open `kcachegrind`.
5. Open the `callgrind.out.xxxxx` file created by valgrind.

## Profiling with gprof
1. Enable `PROFILING` in the build (see above).
2. Run `dune` with the stuff you want to profile, this should generate a `gmon.out` file.
3. Run `gprof dune gmon.out > analysis.txt` (this takes six minutes on my machine).
4. Open `analysis.txt` to see the results.
5. Or create a fancy graph with `cat analysis.txt | gprof2dot | dot -Tpng -o output.png` (needs [this](https://raw.githubusercontent.com/jrfonseca/gprof2dot/master/gprof2dot.py) script).
    * Requires `pip install gprof2dot --user`.