Speed and memory comparison of qbase64 with [cl-base64](http://www.cliki.net/cl-base64) and [s-base64](https://github.com/svenvc/s-base64).

## System

* Processor: 2.3 GHz Intel Core i5
* Memory: 8 GB 2133 MHz LPDDR3
* OS: macOS 10.13.1
* SBCL: 1.4.1
* Library versions
  * qbase64: 0.1.1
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
real         0.77
user         0.71
sys          0.06
  28430336  maximum resident set size
         0  average shared memory size
         0  average unshared data size
         0  average unshared stack size
      7494  page reclaims
         0  page faults
         0  swaps
         0  block input operations
         0  block output operations
         0  messages sent
         0  messages received
         1  signals received
         0  voluntary context switches
       944  involuntary context switches

cl-base64
---------
Result: Success
real         2.91
user         2.80
sys          0.09
 121827328  maximum resident set size
         0  average shared memory size
         0  average unshared data size
         0  average unshared stack size
     30120  page reclaims
         0  page faults
         0  swaps
         0  block input operations
         0  block output operations
         0  messages sent
         0  messages received
         1  signals received
         0  voluntary context switches
      2084  involuntary context switches

s-base64
--------
Result: Success
real         3.78
user         3.70
sys          0.06
  16744448  maximum resident set size
         0  average shared memory size
         0  average unshared data size
         0  average unshared stack size
      4469  page reclaims
         0  page faults
         0  swaps
         0  block input operations
         0  block output operations
         0  messages sent
         0  messages received
         1  signals received
         0  voluntary context switches
      2661  involuntary context switches

decode
======
qbase64
-------
Result: Success
real         1.62
user         1.54
sys          0.06
  25808896  maximum resident set size
         0  average shared memory size
         0  average unshared data size
         0  average unshared stack size
      6853  page reclaims
         0  page faults
         0  swaps
         0  block input operations
         0  block output operations
         0  messages sent
         0  messages received
         1  signals received
         0  voluntary context switches
      1672  involuntary context switches

cl-base64
---------
Result: Success
real         1.89
user         1.68
sys          0.18
 368521216  maximum resident set size
         0  average shared memory size
         0  average unshared data size
         0  average unshared stack size
     90363  page reclaims
         0  page faults
         0  swaps
         0  block input operations
         0  block output operations
         0  messages sent
         0  messages received
         1  signals received
         0  voluntary context switches
      1430  involuntary context switches

s-base64
--------
Result: Success
real         5.11
user         5.01
sys          0.07
  16777216  maximum resident set size
         0  average shared memory size
         0  average unshared data size
         0  average unshared stack size
      4465  page reclaims
         0  page faults
         0  swaps
         0  block input operations
         0  block output operations
         0  messages sent
         0  messages received
         1  signals received
         0  voluntary context switches
      3824  involuntary context switches
```