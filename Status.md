* Linux: Green
* Mac
  * JSC
    * JSC build failures are now treated as warnings
    * Currently fails to build due to CMake build not being up-to-date.
  * Two tests (test_openjpeg and test_the_bullet) in emscripten testsuite throws an exception in 'cmake' process. (Both in emwasm and asm2wasm modes)
* Windows
  * LLVM regression tests are disabled. Logging into the bots showed that the test runner (when run under 'git bash') is actually succeeding but it pops up a console window rather than writing to the output of the parent process, and its exit status it not propagating properly.
  * CMake configuration fails for compiler-rt now