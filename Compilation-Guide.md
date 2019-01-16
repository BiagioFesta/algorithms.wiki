# Compilation Guide
This guide is going to explain how to build the project.

## Requirements
You are going to need some minimal dependencies in order to build the code base.
* Compiler with support for *C++17*.  [Here](https://github.com/BiagioFesta/algorithms/wiki/Tested-Compilers) a list of tested compilers.
* [Git](https://git-scm.com/).
* [Conan](https://conan.io/).
* [CMake](https://cmake.org/).

## Build
#### Get the source code
* Download the source code as repository via git:
~~~~
git clone https://github.com/BiagioFesta/algorithms.git
~~~~

#### Add `Conan` Remote
 * Add external remote to `conan`:
~~~
conan remote add conan-mpusz https://api.bintray.com/conan/mpusz/conan-mpusz
~~~

### Compilation with `CMake`
  * Checkout the root directory of the project:
~~~~
cd algorithms
~~~~

  * Create a convenient build directory:
~~~~
mkdir build
~~~~
~~~~
cd build
~~~~

  * Install libraries dependencies (you can change the `build_type` to `Debug`). 
Be careful, by default `Conan` is going to use `stdlibc++` (default C++ library on GNU compiler). The project does not support this old ABI interface. So you should add the directive `--settings compiler.libcxx=libstdc++11`.
~~~~
conan install --settings build_type=Release --build=missing ..
~~~~

  * Generate build files with `CMake` with the following configuration definitions:
     *  `-DCMAKE_BUILD_TYPE`:
        * `Debug`.
        * `Release`.
     * `-DBUILD_BENCHMARK` (specifies if you want to build benchmark executable as well):
        * `NO` (Default).
        * `YES`.

~~~
cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_BENCHMARK=YES ..
~~~

  * Build the source codes (if you build with `Visual Studio` you need to specify `--config` directive):
~~~
cmake --build . --config Release
~~~

## Conclusions
Your executables will be compiled in the directory `build/bin`.
