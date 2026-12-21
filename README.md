# Tengine on Raspberry Pi 3

ARMv7 CPU inference timing examples for **MobileFaceNet** and **SphereFace** using the legacy [Tengine](https://github.com/OAID/Tengine) runtime and OpenBLAS.

## Benchmark targets

| Model | Source |
| --- | --- |
| MobileFaceNet | [`bench_mobilefacenet-0070.cpp`](bench_mobilefacenet-0070.cpp) |
| SphereFace | [`bench_sphereface06.cpp`](bench_sphereface06.cpp) |

Both examples load a Caffe model, prepare a sample image, execute repeated inference and report mean runtime in microseconds. Output values are reported by feature index. The SphereFace checkpoint contains dummy weights for timing experiments.

## ⏱️ CPU timing

From the benchmark build directory, after preparing the legacy runtime using [SETUP.md](SETUP.md), run either example.

```bash
# SphereFace on one CPU core
./bench_sphereface06 -p 0 -r 100

# MobileFaceNet on four CPU cores
./bench_mobilefacenet-0070 -p 0,1,2,3 -r 100
```

- `-p` selects comma-separated CPU core IDs.
- `-r` specifies timed inference repetitions (default 100).
- `-f` optionally logs results to `repo.log` in the specified directory.

## Hardware and build notes

- Raspberry Pi 3, ARMv7 with OpenBLAS.
- [`makefile.config.RaspberryPi3`](makefile.config.RaspberryPi3) contains the legacy build configuration.
- [`models/`](models/) contains the Caffe models; [`tests/images/`](tests/images/) contains the sample input.
- These historical benchmark sources target the Tengine 0.1 API. See [setup instructions](SETUP.md) for integration with the legacy benchmark build.
