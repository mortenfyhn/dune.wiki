Welcome to Morten's single-page DUNE wiki!

# Building
1. Clone this repo somewhere.
2. Create a build directory somewhere.
3. Run `cmake <path to dune source>` from the build dir.
    * Add `-G Ninja` if you want to use [Ninja](https://ninja-build.org/) instead of the default [Make](https://www.gnu.org/software/make/). (Ninja is a bit faster, especially for incremental builds.)
    * Add `-DTESTS=1` if you want to build the tests as well.
    * Add `-DDEBUG=1` if you want to build with debug symbols.
    * Add `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON` to create a `compile_commands.json` file for e.g. `clang-tidy`.
    * Example: `cmake ../dune -G Ninja -DTESTS=1`.
4. Build by runnig `make` (or `ninja`) from the build dir.

# Static analysis
1. Install [clang-tidy](http://clang.llvm.org/extra/clang-tidy/): `sudo apt install clang-tidy`.
    * For a newer version try e.g. `sudo apt install clang-tidy-5.0`.
1. Run `cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=ON` in the build dir.
2. Build the project.
3. Lint entire project: `run-clang-tidy-3.8.py` (or whatever version is installed) in the build dir.
5. Lint specific files: `clang-tidy -p <path to build dir> <files>` in the source dir.

# Automatic formatting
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