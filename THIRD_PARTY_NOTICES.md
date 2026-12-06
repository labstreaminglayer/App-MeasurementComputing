# Third-party notices - MCCOutlet

MCCOutlet itself is MIT licensed (see `LICENSE`). Release builds bundle or
statically link the third-party components below. Full license texts are in
the `licenses/` directory next to this file (macOS: `MCCOutlet.app/Contents/Resources/licenses/`).

| Component | Version | License | Where it is used |
|---|---|---|---|
| liblsl | `LSL_FETCH_REF` in `CMakeLists.txt` | MIT (`licenses/liblsl-MIT.txt`) | macOS, Linux (shared library / `lsl.framework`) |
| uldaq (MCC DAQ driver) | `ULDAQ_GIT_TAG` in `cmake/Uldaq.cmake` | MIT (`licenses/uldaq-MIT.txt`) | All platforms (statically linked) |
| Qt 6 (Core, Gui, Widgets, Svg, DBus, plugins) | 6.8.3 in the macOS release (Qt installed by CI via `jurplel/install-qt-action`) | LGPL-3.0 (`licenses/LGPL-3.0.txt`, `licenses/GPL-3.0.txt`) | macOS app bundle only. Linux packages depend on the system Qt (`libqt6widgets6`) and do not bundle it |
| libusb-1.0 | Homebrew `libusb` formula current at build time (CI `brew install libusb`; exact version not pinned) | LGPL-2.1-or-later (`licenses/LGPL-2.1.txt`) | macOS app bundle only (`libusb-1.0.0.dylib`). Linux uses the system libusb |

## LGPL components: source and replacement

Qt and libusb are dynamically linked (shared libraries / frameworks inside the
application bundle) and may be replaced with your own build of the same
library version; the application does not need to be relinked. On macOS,
replace the file in `MCCOutlet.app/Contents/Frameworks` (re-sign the app
afterwards with `codesign`).

Corresponding source code for the bundled versions:

- Qt: https://download.qt.io/official_releases/qt/ (e.g. `6.8/6.8.3/submodules/`), repositories at https://code.qt.io/cgit/qt/
- libusb: https://github.com/libusb/libusb (releases at https://github.com/libusb/libusb/releases)

## Other components

- liblsl: https://github.com/sccn/liblsl (MIT). Its license text is `licenses/liblsl-MIT.txt`.
- uldaq: https://github.com/mccdaq/uldaq (MIT). Copyright (c) 2018 Measurement Computing; license text in `licenses/uldaq-MIT.txt`.
