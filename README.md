# BeatSaverPlusPlus
A C++ library to interact with beatsaver's API in (a)synchronous contexts.

## Building with QPM2

Run `qpm2 ndk resolve`, `qpm2 restore` and `qpm2 qmod zip` to create
`BeatSaverPlusPlus.qmod`. The QMOD includes `libzip.so` alongside the library.
Use `qpm2 qpkg beatsaverplusplus.qpkg` to build the development package.

After restoring the package in a consumer, include `<beatsaverplusplus/BeatSaver.hpp>`.
