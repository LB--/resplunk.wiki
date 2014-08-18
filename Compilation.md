&lt;&lt; [[Home]]

Both the server and the client can be compiled via CMake. You need CMake 3, not CMake 2. Just checkout the appropriate branch and make a `build` folder to run cmake from.
# Server
The server currently has no dependencies. You _will_ need a compiler that supports C++1z to compile it. Clang 3.6.0 on Windows (via the [LLVM snapshots](http://llvm.org/builds/) for Visual Studio) works with some effort. Example cmake invocation:
```sh
cmake -G "Visual Studio 12 2013" -T LLVM-vs2013 -DCMAKE_CXX_FLAGS="-D_HAS_EXCEPTIONS=0 -Xclang -std=c++1z" ../
```
Unfortunately you may need to modify some of Visual Studio's header files to make them conform to the C++ standard (and to properly conform to `_HAS_EXCEPTIONS=0` in some cases).
* `std::numeric_limits<>::min()` and `::max()` need to be `constexpr`
* Assume [`__uncaught_exception()`](http://msdn.microsoft.com/en-us/library/ff770584.aspx) always returns false

# Client
The client depends on [Magnum](https://github.com/mosra/magnum) for rendering - you will need to install it and properly set `CMAKE_INSTALL_PATH` with every invocation of cmake.