## LIBXSMM backend

Fastor is a stand-alone library and does not depend on any external BLAS for it's linear algebra routines. However, given that Fastor's primary focus is on speeding up operations on small tensors, it also provides switching backeneds to [libxsmm](https://github.com/hfp/libxsmm) for small matrix-matrix and matrix-vector multiplications if need be.

To activate libxsmm backend, you need to first download and build libxsmm as static or dynamic shared library and then compile your Fastor's code by issueing `-DUSE_LIBXSMM_BACKEND` flag to the compiler. Then you need to link to libxsmm as `-L/path/to/libxsmm/lib/ -lxsmm -lblas -ldl`. Fastor will automatically switch to libxsmm for all `matmul` routines.

The switch can also be configured based on square and non-square matrix sizes using compiler flags `BLAS_SWITCH_MATRIX_SIZE_S` and `BLAS_SWITCH_MATRIX_SIZE_NS`. The default value is 17 for square matrices, that is matrices with sizes equal or bigger than `17x17` will be dispatched to BLAS if one is available. But might be best experimenting with this value on your own architecture. The default value for non-square matrices is `cbrt(M*K*N)>13`.

Here is a Google benchmark of a complex Kalman filter problem implemented in Fastor (that uses a lot matmul operations on square matrices) using built-in matmul vs libxsmm dispatched matmul:

~~~
BUILT-IN MATMUL:

Run on (8 X 2300 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 6144 KiB (x1)
Load Average: 1.31, 1.23, 1.06
------------------------------------------------------------------------------------
Benchmark                                          Time             CPU   Iterations
------------------------------------------------------------------------------------
CovarianceUpdateFastor<8>                        261 ns          261 ns      2574429
CovarianceUpdateFastor<16>                      1117 ns         1116 ns       614202
CovarianceUpdateFastor<32>                      7025 ns         7019 ns        99416
CovarianceUpdateFastor<64>                     48338 ns        48306 ns        14543
CovarianceUpdateFastor<128>                   361356 ns       361054 ns         1912
```
~~~ 

~~~
LIBXSMM DISPATCHED MATMUL:

Run on (8 X 2300 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 6144 KiB (x1)
Load Average: 1.31, 1.23, 1.06
------------------------------------------------------------------------------------
Benchmark                                          Time             CPU   Iterations
------------------------------------------------------------------------------------
CovarianceUpdateFastor<8>                        264 ns          264 ns      2614574
CovarianceUpdateFastor<16>                      1127 ns         1127 ns       620507
CovarianceUpdateFastor<32>                      5553 ns         5550 ns       123622
CovarianceUpdateFastor<64>                     30319 ns        30296 ns        23204
CovarianceUpdateFastor<128>                   204550 ns       195397 ns         3583
~~~

Default switches were used for dispatching.