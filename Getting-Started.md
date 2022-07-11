# Quick Start
## Requirements

* [CMake](https://cmake.org) 3.13
* [OpenBLAS](https://www.openblas.net/) (Intel MKL is recommended)

## Supported Compilers

| Compiler      | Versions Tested |
|:--------------|----------------:|
| GCC           | 10              |
| Clang         | 11              |
| Visual Studio | VS2022          |
| XCode         | 13.0            |
| Intel         | 2021            |

## Obtaining the Source Code

The source code can be obtained from:

        git clone git@github.com:stigrs/scilib.git

## Building the Software

These steps assumes that the source code of this repository has been cloned
into a directory called `scilib`.

1. Create a directory to contain the build outputs:

        cd scilib
        mkdir build
        cd build

2. Configure CMake to use the compiler of your choice (you can see a list by
   running `cmake --help`):

        cmake -G "Visual Studio 17 2022" ..

3. Build the software (in this case in the Release configuration):

        cmake --build . --config Release

4. Run the test suite:

        ctest -C Release

5. Install the software:

        cmake --build . --config Release --target install

   All tests should pass, indicating that your platform is fully supported.
