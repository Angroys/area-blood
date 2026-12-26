# area-blood: a port of the Python library area in Blood

area-blood is an independent port of part of the Python library [area](https://github.com/scisco/area) 1.1.1 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: area of a GeoJSON shape on the globe. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/geo.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`area` for `Polygon`, `MultiPolygon` and `GeometryCollection`, as a dict or as JSON text

**Limits:** Equal to the original within a relative difference of 1e-12. Reading the coordinates out of Python lists takes most of the time.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/area-blood.git
cd area-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("area")
```

## Tests

3 tests in Blood, and 261 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Polygon with 5,000 points | 1.89 | 0.874 | 2.2 times faster |
| 100 polygons with 30 points | 1.12 | 0.642 | 1.7 times faster |
| One square | 0.00256 | 0.00446 | 1.7 times slower |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can area-blood replace the Python library area?

Only for the part it covers: `area` for `Polygon`, `MultiPolygon` and `GeometryCollection`, as a dict or as JSON text. Equal to the original within a relative difference of 1e-12. Reading the coordinates out of Python lists takes most of the time. For input it does not cover it stops with an error. You build it yourself, and importing area still loads the original.

### Is area-blood faster than area?

In the main task (Polygon with 5,000 points) this project measured 1.89 ms for the original and 0.874 ms for the Blood version, which is 2.2 times faster. 1 of the 3 measured tasks was slower.

### Does area-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under BSD-2-Clause, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
