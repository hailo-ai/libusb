# CMake build files attribution

`CMakeLists.txt`, `config.h.in`, `examples/CMakeLists.txt`, `tests/CMakeLists.txt` and `LICENSE.libusb-cmake`
are taken from the **libusb-cmake** project:

- Source: https://github.com/libusb/libusb-cmake
- Version: v1.0.30-0
- Commit: c8477c1
- Author: the libusb-cmake project (libusb organization)
The libusb-cmake license is included in `LICENSE.libusb-cmake`.

## Local modification

`CMakeLists.txt`: `LIBUSB_ROOT` changed from `"libusb/libusb"` to `"libusb"`.
Upstream libusb-cmake vendors the libusb sources one level deeper (`libusb/libusb/`);
here the wrapper lives at the root of the libusb tree itself, so the sources are at
`libusb/`. All other files are unmodified.
