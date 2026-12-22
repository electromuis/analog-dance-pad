Building

Windows CMD
```
git clone https://github.com/microsoft/vcpkg
set VCPKG_ROOT=vcpkg
set PATH=%VCPKG_ROOT%;%PATH%
cmake --preset=default
cmake --build build
```

macOS (tested on Apple Silicon)
```
brew install cmake pkgconf
git submodule update --init
cmake -S . -B build
cmake --build build
```
vcpkg bootstraps itself and builds the dependencies on the first configure.
Run `build/adp-tool` for the GUI or `build/adp-cli` for the command line.

Note: while adp-tool or adp-cli is connected to the pad it holds the device
exclusively, so games will not see the pad's input. Quit the tool before
playing.
