Speed and memory comparison of qbase64 with [cl-base64](http://www.cliki.net/cl-base64) and [s-base64](https://github.com/svenvc/s-base64).

## System

* Processor: 2.3 GHz Intel Core i5
* Memory: 8 GB 2133 MHz LPDDR3
* OS: macOS 10.13.1
* SBCL: 1.4.1
* Library versions
  * qbase64: 0.1.0
  * cl-base64: 3.1
  * s-base64: 2

## Running

In the `benchmark/` directory, create a 100 MB binary file called `test.bin` and its base64 encoded version called `test-base64.txt`.

Run the following command:

```
sbcl --load benchmark.lisp --eval '(base64-benchmark::run! (list "encode" "decode") (list "qbase64" "cl-base64" "s-base64"))' --quit
```

## Results

```
encode
======
qbase64
-------
Result: Success
real         0.89
user         0.79
sys          0.06
  28372992  maximum resident set size
         0  average shared memory size
         0  average unshared data size
         0  average unshared stack size
      7484  page reclaims
         0  page faults
         0  swaps
         0  block input operations
         0  block output operations
         0  messages sent
         0  messages received
         1  signals received
         0  voluntary context switches
      1281  involuntary context switches

cl-base64
---------
Result: Success
real         3.00
user         2.81
sys          0.09
 121819136  maximum resident set size
         0  average shared memory size
         0  average unshared data size
         0  average unshared stack size
     30118  page reclaims
         0  page faults
         0  swaps
         0  block input operations
         0  block output operations
         0  messages sent
         0  messages received
         1  signals received
         0  voluntary context switches
      2396  involuntary context switches

s-base64
--------
Result: Success
real         3.86
user         3.72
sys          0.07
  16781312  maximum resident set size
         0  average shared memory size
         0  average unshared data size
         0  average unshared stack size
      4453  page reclaims
        13  page faults
         0  swaps
         0  block input operations
         0  block output operations
         0  messages sent
         0  messages received
         1  signals received
         2  voluntary context switches
      3249  involuntary context switches

decode
======
qbase64
-------
Result: Success
real         1.68
user         1.57
sys          0.07
  25812992  maximum resident set size
         0  average shared memory size
         0  average unshared data size
         0  average unshared stack size
      6855  page reclaims
         0  page faults
         0  swaps
         0  block input operations
         0  block output operations
         0  messages sent
         0  messages received
         1  signals received
         0  voluntary context switches
      1708  involuntary context switches

cl-base64
---------
Result: Success
real         1.92
user         1.68
sys          0.19
 368517120  maximum resident set size
         0  average shared memory size
         0  average unshared data size
         0  average unshared stack size
     90362  page reclaims
         0  page faults
         0  swaps
         0  block input operations
         0  block output operations
         0  messages sent
         0  messages received
         1  signals received
         0  voluntary context switches
      1727  involuntary context switches

s-base64
--------
Result: Success
real         5.25
user         5.06
sys          0.08
  16769024  maximum resident set size
         0  average shared memory size
         0  average unshared data size
         0  average unshared stack size
      4474  page reclaims
         0  page faults
         0  swaps
         0  block input operations
         0  block output operations
         0  messages sent
         0  messages received
         1  signals received
         0  voluntary context switches
      4397  involuntary context switches
```