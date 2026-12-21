# Tengine setup on Raspberry Pi 3 (ARMv7)

This example was developed for the legacy Tengine 0.1 API. Use a compatible Tengine release or source checkout. Current Tengine releases may use different build commands.

## Dependencies and library build

```bash
sudo apt install libprotobuf-dev protobuf-compiler libboost-all-dev libgoogle-glog-dev libopencv-dev libopenblas-dev
```

In the Tengine source directory, copy the example configuration.

```bash
cp makefile.config.example makefile.config
```

Enable `CONFIG_ARCH_BLAS=y` and use the supplied [`makefile.config.RaspberryPi3`](makefile.config.RaspberryPi3) as a reference for ARMv7. Keep `CONFIG_ARCH_ARM64` disabled for a 32-bit ARMv7 build and enable the Caffe serializer.

```bash
make
make install
```

## Benchmark examples

Copy the two benchmark `.cpp` files and the `models/` and `tests/` directories into `tengine/examples/benchmark`. Rebuild the legacy benchmark examples with the compatible Tengine installation.

```bash
cd tengine/examples/benchmark
mkdir -p build
cd build
cmake -DTENGINE_DIR=/path/to/tengine ..
make
```

The benchmarks use the model and sample image paths relative to the `build` directory. The historical build instructions have not been re-tested on current hardware or Tengine versions.
