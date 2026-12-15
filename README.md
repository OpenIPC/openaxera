# OpenAxera

Open-source parts of the Axera AX620E-family camera SDK: the sensor drivers, the MSP API headers and the SDK samples, built with OpenIPC's musl toolchain. Used by [OpenIPC](https://openipc.org/) firmware and can be used on its own.

## Supported hardware

| SoC family | Parts | CPU | Memory | CHIPARCH |
|------------|-------|-----|--------|----------|
| AX620E | AX620Q, AX620QX, AX630C, AX631 | 2× Cortex-A53 (aarch64) | 256 MiB (AX620Q) to 1–4 GiB (AX630C) | `ax620e` |

Tested on a Xiongmai IVG-A6 (AX620Q, SC450AI, SPI NOR) with OpenIPC's 4.19.125 kernel.

## Source

The Axera AX620E SDK, version V3.0.0_20250319114413, the newest AX620E-family SDK with both kernel modules and userspace libraries.

The kernel modules, the userspace MSP libraries, the ISP tuning `.bin` files and the AI-ISP `.axmodel` files are binaries and ship in OpenIPC firmware's `axera-osdrv-ax620e` package.

## Layout

| Path | Contents |
|------|----------|
| `include/` | MSP API headers (`ax_*_api.h`, `ax_global_type.h`, ...) |
| `libraries/sensor/ax620e/` | Sensor drivers: SmartSens SC035HGS, SC200AI, SC450AI, SC500AI, SC850SL; OmniVision OS04A10, OS04D10, OS12D40; a dummy sensor; shared `i2c`, `common`, `include`, `mipi_switch` |
| `samples/` | SDK samples (VIN, IVPS, VENC, RTSP, NPU, IVE, ISP 3A, SKEL, audio, ...) and OpenIPC's `snapshot` |
| `docs/` | Notes on running the vendor stack on OpenIPC |

## Building

Sensor libraries (`libsns_<sensor>.so`, default tuning compiled in):

```sh
make -C libraries CROSS_COMPILE=aarch64-openipc-linux-musl-
```

Samples, against the vendor libraries and the firmware's `libglibc-compat.so`:

```sh
make -C samples CROSS_COMPILE=aarch64-openipc-linux-musl- \
	AX_LIBDIR=<dir with libax_*.so> COMPAT_LIBDIR=<dir with libglibc-compat.so> \
	AUDIO_SYSROOT=<dir with tinyalsa and libsamplerate>
```

The samples are `vin`, `snapshot` and `audio`. `audio` also needs tinyalsa and libsamplerate: `AUDIO_SYSROOT` is a directory with their `include/` and `lib/`, such as the firmware's `staging/usr`. It records, plays and encodes PCM, G.711 and G.726; AAC and Opus need `SAMPLE_AUDIO_AAC=faac` or `fdk` and `SAMPLE_AUDIO_OPUS=1`, with the codec libraries in `AX_LIBDIR`.

See [docs/musl.md](docs/musl.md) for why the samples link the way they do.

## License

GPL-3.0, see [LICENSE](LICENSE). Files imported from the Axera SDK keep their original headers.
