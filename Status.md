* Linux: green.
* Mac
  * JSC
    * JSC build failures are now treated as warnings
    * 8 failing JSC tests that end with "wasm-no-cjit-yes-tls-context" (failures due to segmentation fault)
    * Tests failing because lld binary not present.
* Windows: Failing to configure because it can't find Python 2.7