# Known Issues

There are some known issues in the Fujitsu Compiler Test Suite. Please see the linked issue pages for details.

- [Cannot be compiled or executed correctly by any existing version of Flang](https://github.com/fujitsu/compiler-test-suite/issues/22)
- [Unexpected error caused by parallel file read/write](https://github.com/fujitsu/compiler-test-suite/issues/2)
- [Implementation-defined/unspecified/undefined behavior](https://github.com/fujitsu/compiler-test-suite/issues/3)
- [Compilation with fast-math flags](https://github.com/fujitsu/compiler-test-suite/issues/4)
- [Linux/AArch64-specific test](https://github.com/fujitsu/compiler-test-suite/issues/5)

If you find another issue, please let us know in [a GitHub issue](https://github.com/fujitsu/compiler-test-suite/issues/new).

In addition, there are some other issues when using current Flang (as of 2024-06-14).

- The following test program needs too large memory (over 200 GiB) at compile-time. It may cause out-of-memory.
  ```
  Fortran/0101/0101_0030.f90
  ```
- The following test programs take a long time (90 min. on A64FX) at compile-time.
  ```
  Fortran/0106/0106_0033.F90
  Fortran/0106/0106_0034.F90
  ```
