# Requirements

* CMake 2.8+
* libxml2 (requires [zlib](http://www.zlib.net/))
* Boost
* OpenSSL

# Building

If you have tarball with recent library version, unpack it and change current directory to library sources. Then enter following commands:

    $ cmake .
    $ make install

Tests are not built by default. Just configure cmake to generate specific rules if you need them:

    $ cmake -D build_tests=ON .
    $ make