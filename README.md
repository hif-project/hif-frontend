# hif-frontend

**hif-frontend** provides `verilog2hif` and `vhdl2hif` — Flex/Bison-based parsers that translate Verilog and VHDL source into the HDL-Independent Format (HIF), the shared intermediate representation used across this toolchain.

Part of the HIF project. See https://github.com/hif-project for the
complete list of repositories and tools.

![CI](https://github.com/hif-project/hif-frontend/actions/workflows/ci.yml/badge.svg?branch=develop)

## Requirements

- Linux (primary platform, tested in CI); macOS also works, see [Building on macOS](#building-on-macos)
- CMake ≥ 3.20, a C++17 compiler (GCC or Clang)
- Flex, Bison
- Poco libraries (Foundation, Util, XML), required by hif-core
- A build of [hif-core](https://github.com/hif-project/hif-core)
- (Optional) Doxygen for documentation (also needs git and network access, to download the theme)
- (Optional) clang-tidy for static analysis

On Ubuntu/Debian:

```sh
# Option 1: required packages only
sudo apt install build-essential cmake flex bison libpoco-dev

# Option 2: everything, including documentation and static analysis
sudo apt install build-essential cmake flex bison libpoco-dev git doxygen clang-tidy
```

## Building

All commands below are run from the repository root. `hif-core` is expected as a sibling directory (`../hif-core`); build it first (no install needed):

```sh
cmake -B ../hif-core/build -S ../hif-core
cmake --build ../hif-core/build --parallel
```

Then build this repository:

```sh
cmake -B build
cmake --build build --parallel
```

If `hif-core` is somewhere else and not installed system-wide, point CMake at its headers and library:

```sh
cmake -B build -DHIF_INCLUDE_DIR=/path/to/hif-core/include -DHIF_LIBRARY=/path/to/hif-core/build/libhif.so
```

## Running tests

```sh
ctest --test-dir build --output-on-failure
```

## Examples

`examples/` contains sample Verilog/VHDL inputs used for manual exercising of `verilog2hif`/`vhdl2hif`; they aren't run automatically by the build or by CTest.

## Code analysis

The clang-tidy targets exist only if `clang-tidy` is installed. clang-tidy also needs the compilation database, which this repository does not generate by default, so configure with it enabled first:

```sh
cmake -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
cmake --build build --parallel
```

Then:

```sh
cmake --build build --target frontend_clang_tidy       # report
cmake --build build --target frontend_clang_tidy_fix   # apply automatic fixes
```

To save the report, or to check a single file:

```sh
cmake --build build --target frontend_clang_tidy > build/tidy-report.txt 2>&1
clang-tidy -p build src/verilog2hif/FixDescription_1.cpp
```

`frontend_clang_tidy_fix` rewrites the sources, even where there are compiler errors: commit your work first and review the diff afterwards.

## Documentation

If Doxygen is available:

```sh
cmake --build build --target frontend_documentation
```

## Building on macOS

Tested on Apple Silicon with AppleClang (Xcode Command Line Tools) and Homebrew. The steps are the same as on Linux, with these differences.

Install the dependencies with Homebrew:

```sh
# Option 1: required packages only
brew install cmake bison flex poco

# Option 2: everything, including documentation and static analysis
brew install cmake bison flex poco doxygen graphviz llvm
```

Build `hif-core` first, as described in its README (section "Building on macOS").

Two settings are needed when configuring this repository:

- **Bison**: macOS ships Bison 2.3, which fails with `bison: invalid option -- W`. Pass Homebrew's Bison 3.x to CMake with `-DBISON_EXECUTABLE`. CMake stores the choice in its cache, so changing the `PATH` is not enough, and the option must be given again after deleting `build/`.
- **C++17**: the `hif-core` headers need C++17, and AppleClang defaults to an older standard (errors such as `no template named 'is_integral_v' in namespace 'std'`). Pass `-DCMAKE_CXX_STANDARD=17`. GCC on Linux already defaults to C++17.

```sh
cmake -B build \
  -DBISON_EXECUTABLE="$(brew --prefix bison)/bin/bison" \
  -DCMAKE_CXX_STANDARD=17
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

The configure output should show `Building parser with bison 3.x`.

If `hif-core` is not a sibling directory, the library is `libhif.dylib` instead of `libhif.so`:

```sh
cmake -B build -DHIF_INCLUDE_DIR=/path/to/hif-core/include -DHIF_LIBRARY=/path/to/hif-core/build/libhif.dylib
```

For the clang-tidy targets, put Homebrew's `llvm` at the end of the `PATH` before configuring (`export PATH="$PATH:$(brew --prefix llvm)/bin"`), as in the `hif-core` README.

`libhif.dylib` is a shared library: `verilog2hif` and `vhdl2hif` load it at every run, so rebuilding `hif-core` changes their behaviour without rebuilding this repository.

## License

BSD 2-Clause. See [LICENSE.md](LICENSE.md).
