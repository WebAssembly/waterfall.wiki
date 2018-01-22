* Linux: Green
* Mac
  * JSC build failures are still treated as warnings
  * In emscripten test suite, [NODERAWFS](https://github.com/kripken/emscripten/pull/6008)-related tests are failing. Sent out a [PR](https://github.com/kripken/emscripten/pull/6121) to disable them, which is in review.
* Windows
  * compiler-rt cmake configuration fails with message `CMAKE_C_STANDARD_COMPUTED_DEFAULT should be set for Clang`