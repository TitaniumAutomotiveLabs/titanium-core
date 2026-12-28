# TITANIUM CORE 1.0.0 · source handoff

The attached Git bundle contains the complete source history of the simulation demo. The pinned commit and tag are **inside the bundle**. The outer repository holds the delivery files only.

Download both files into an empty directory, then run on Linux with Git installed.

```sh
set -e
echo 'd84f377daa6076e6860270c8f3e9931dcf8242e4ac6a468f60603206ff898b50  TITANIUM-CORE-1.0.0.bundle' | sha256sum -c -
git clone TITANIUM-CORE-1.0.0.bundle core-src
cd core-src
git checkout --detach v1.0.0
test "$(git rev-parse HEAD)" = 24fe3540c843422a62b8d1e6323bcaee736be052
```

Continue in the same shell from the extracted source directory. The following instructions come from its README.

Two instrument pages for a 1280 x 480 display. Synthetic data only.
No vehicle telemetry, diagnostic requests, keys, installer or QNX files.
Use arrows to switch pages, select to reset peaks and Back/Escape to exit.
A 24-second loop includes a simulated shift. These values are not vehicle limits.

## Reproduce on Linux
Use NBTFoundry/sdk v0.17.0 (0ea6d572efcde40a8f32a22d41b224fd50cd980b)
with its submodules, Linux desktop build dependencies and nbt-toolchain 1.3.0.
Run from the source directory with the SDK at ~/sdk or adjust NBT_SDK_DIR.

```sh
export NBT_SDK_DIR="$HOME/sdk"
make test
make -j2 host
python3 tools/first_frame.py build/titanium-core-host
make -j2 qnx
```

## Reference for this revision

The developer observed three identical Linux host checks at 1280 x 480.
Expected output with an empty data directory is `first frame e9c93b5d`.
The desktop displayed both Performance and Temperatures. The host reported
a DRI3 warning during interactive display, but rendered both pages.
The ARM cross-build completed. QNX SP1 import validation and startup in
the QNX VM are pending. This is a separate reduced demo with new graphics.
Its results apply only to CORE. No hardware test is claimed.

## Optional validation in a prepared QNX test environment
Set QNX65_SP1_SYSROOT to the authorized SP1 target/qnx6 directory.
Set QNX65_TOOLS and QNX65_QEMU_DIR per the SDK VM runner.
Run `make qnx-check` then `make vm-test` with NBT_SDK_DIR exported as above.
The latter compares the VM log with a fresh host first frame.
Report any unresolved imports, skipped checks or startup errors.
A headless match does not test the vehicle display. No vehicle install is requested.

## Credits
Source under MPL-2.0, see LICENSE. Window lifecycle, UI helpers, navigation
and make rules adapted from https://github.com/NBTFoundry/nf-gauges.
External SDK https://github.com/NBTFoundry/sdk and its dependencies, including
LVGL and fonts, are required separately. This snapshot ships no font glyphs.
Review their notices before distributing any binary.
