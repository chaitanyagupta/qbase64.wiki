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
+-----------+-----------+----------+--------------+
| benchmark | library   | run time | max rss (MB) |
+-----------+-----------+----------+--------------+
| decode    | qbase64   | 1.67     | 24.64        |
| decode    | cl-base64 | 1.87     | 351.47       |
| decode    | s-base64  | 5.13     | 15.98        |
+-----------+-----------+----------+--------------+
| encode    | qbase64   | 0.76     | 27.12        |
| encode    | cl-base64 | 2.91     | 116.18       |
| encode    | s-base64  | 3.94     | 15.99        |
+-----------+-----------+----------+--------------+
```