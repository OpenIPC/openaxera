# The vendor stack on musl

The arm64 MSP libraries (`libax_sys.so`, `libax_proton.so`, `libax_engine.so`, ...) are linked against glibc. OpenIPC runs them on musl through the firmware's `glibc-compat` package, which provides the glibc-only entry points they import (`__xstat`, `__fxstat`, `__isoc99_sscanf`, `__vfprintf_chk`, `mmap64`, `__pthread_mutex_lock`, ...) and links `libc.so.6`, `libpthread.so.0`, `libdl.so.2`, `librt.so.1`, `libm.so.6` and `ld-linux-aarch64.so.1` to musl's `libc.so`.

An application that uses them needs three things at link time:

- `-lglibc-compat` before the vendor libraries, so its symbols win over musl's of the same name (musl's own `__xstat` family fills a different struct on 32-bit ARM).
- `-Wl,--allow-shlib-undefined`, as the vendor libraries still name glibc's versioned symbols.
- `-Wl,-z,stack-size=4194304`. musl gives a thread 128 KiB of stack unless told otherwise, and takes the default from the executable's `PT_GNU_STACK`. The ISP's AE/AWB threads need more: with musl's default the pipeline crashes with SIGSEGV right after the camera opens.

`samples/Makefile` does all three. `libax_audio` calls tinyalsa (`pcm_*`, `mixer_*`) and libsamplerate (`src_*`) without linking them, so an audio application links both itself; OpenIPC builds them with musl. tinyalsa 2.0.0 needs two upstream fixes on aarch64 (`pcm_state()` through SYNC_PTR, and the ring buffer boundary): without them captures return at once with stale data. OpenIPC firmware carries both.
