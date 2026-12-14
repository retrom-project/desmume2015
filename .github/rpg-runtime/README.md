# DeSmuME 2015 Web Core Build for Retrom

This directory builds the single-threaded EmulatorJS WebAssembly bundle (`desmume2015-wasm.data`) for `retrom-runtime` with on-demand HTTP Range Content I/O support.

## What this fork adds

- Enables `-s ASYNCIFY_STACK_SIZE=65536 -s ASYNCIFY_IMPORTS=wasi_snapshot_preview1.fd_read` when linking with pinned `EmulatorJS/RetroArch` (`6dd4353937ef48b6ec0bfbdbb15d1c5992d86927`), single-threaded (`EMULATORJS_THREADS=0`, `HAVE_THREADS=0`, `HAVE_CHD=0`). Upstream `desmume2015` already skips the boot CRC32 scan when `!CommonSettings.loadToMemory`.
- Patches `desmume2015_libretro.js` via `expose-content-io-asyncify.py` to expose `Module.retromContentIOAsyncify` and `Module.retromWhenAsyncifyDone`, suppress premature `MainLoop.resume()` while `Module.retromContentIOStartupPending` is set, and keep multi-iovec `doReadv` rewind-safe across Asyncify unwinds.

## Local commands

```bash
python3 .github/rpg-runtime/test-expose-content-io-asyncify.py
mkdir -p /tmp/desmume2015-candidate
.github/rpg-runtime/build-candidate.sh /tmp/desmume2015-candidate
```
