# pymorton-blood: a port of the Python library pymorton in Blood

pymorton-blood is an independent port of part of the Python library [pymorton](https://github.com/trevorprater/pymorton) 1.0.5 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: Morton codes (Z-order curve) for integers and coordinates. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/algorithms.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

all public functions: `interleave`, `deinterleave2`, `deinterleave3` and the two for latitude and longitude

**Limits:** One call does so little work that crossing from Python to Blood takes most of the time. `interleave2_many` is an extra that pymorton does not have. The original also prints a usage line on errors.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/pymorton-blood.git
cd pymorton-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("pymorton")
```

## Tests

4 tests in Blood, and 392 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Interleave 1,000 pairs, one call each | 1.02 | 1 | about the same |
| Split 1,000 codes, one call each | 0.88 | 0.975 | 1.1 times slower |
| Encode 300 coordinates, one call each | 1.57 | 0.542 | 2.9 times faster |
| Interleave 1,000 pairs with the extra batch function | 1.01 | 0.0172 | 59 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can pymorton-blood replace the Python library pymorton?

Only for the part it covers: all public functions: `interleave`, `deinterleave2`, `deinterleave3` and the two for latitude and longitude. One call does so little work that crossing from Python to Blood takes most of the time. `interleave2_many` is an extra that pymorton does not have. The original also prints a usage line on errors. For input it does not cover it stops with an error. You build it yourself, and importing pymorton still loads the original.

### Is pymorton-blood faster than pymorton?

In the main task (Interleave 1,000 pairs, one call each) this project measured 1.02 ms for the original and 1 ms for the Blood version, which is about the same. 1 of the 4 measured tasks was slower.

### Does pymorton-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
