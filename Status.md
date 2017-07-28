* Linux: [Changes to python invoking of googletest lit tests](https://llvm.googlesource.com/llvm/+/2c420717ff9ce931dd9ac120e0f7c66a2131be55) broke the build, and other upstream bots as well. [Path author is aware](https://reviews.llvm.org/D35909#824162)
* Mac
  * JSC
    * JSC build failures are now treated as warnings
    * Currently, a link error probably due to build system being out of date.
    * Previously, 8 failing JSC tests that end with "wasm-no-cjit-yes-tls-context" (failures due to segmentation fault)
* Windows: Failing to configure because it can't find Python 2.7