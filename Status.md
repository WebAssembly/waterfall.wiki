* All: Failing to sync because the [GoogleSource LLVM mirror](https://llvm.googlesource.com/llvm/) is 2 days behind.
* Linux: green
* Mac: CMake build of JSC has been broken for more than a week. May have something to do with our builder's configuration of Mach exception headers.
* Windows: LLVM build has been broken for more than a week; llvm-tblgen is failing to run because it can't dynamically load dbghelp.dll.