---
title: Building NSIS for Linux
last_modified: 2026-12-02
---

NSIS (Nullsoft Scriptable Install System) is a tool that allows developers to create Windows installers. While the official builds of NSIS are intended to be run on Windows, it is very possible that you may want to use it on a Linux host while cross-compiling software for Windows.

You could run NSIS under Wine, but this may be inconvenient or slow in build pipelines. Thankfully NSIS supports building a native Linux version of `makensis`, which is the compiler that takes NSIS scripts and produces Windows installers, while using files from the official Windows releases for everything else.

<!--more-->

## The theory
When you download the latest ZIP of NSIS from [SourceForge](https://sourceforge.net/projects/nsis/files/NSIS%203/), the archive contains Windows binaries in different places.

The `Bin/` directory contains development tools that are intended to be run on Windows in the official distribution. The main component is `Bin/makensis.exe` which is the NSIS compiler. Do note that there is also a `makensis.exe` in the root of the archive, but this is just a stub that runs the `Bin/makensis.exe` executable. There is also `makensisw.exe` which is a GUI frontend that requires Win32 to run, and `NSIS.exe` which is like a main menu for the NSIS tools, you can delete those.

Everything else in the archive would be identical in a Linux release. NSIS works by using different types of stub Windows executables that are found in the `Stubs/` folder, as well as bundling plugins distributed as DLLs in `Plugins/` if specified in the installer script. These are used by makensis to construct the final installer, and will always target Windows as that is where you want the resulting installer to run on.

So when building NSIS for Linux, you essentially make a cross-compiler where the only thing that is actually native to Linux is the `makensis` executable. Everything else is just universal data for `makensis`.

To build simply `makensis` from source, you will need a native Linux C++ compiler, `scons` and development libraries for zlib. No Windows cross-compiler is necessary. Clone the latest release of NSIS from their Git mirror and then run the following `scons` command:

```bash
git clone --depth 1 --branch v313 https://github.com/NSIS-Dev/nsis
scons -j8 SKIPSTUBS=all SKIPPLUGINS=all SKIPUTILS=all SKIPMISC=all NSIS_CONFIG_CONST_DATA_PATH=no PREFIX=. install-compiler
```

You can then surgically create your own custom NSIS build by removing everything in `Bin/` and placing your new `makensis` there. Then also delete all the executables in the root of the release archive and replace the makensis.exe stub with this shell script:

```bash
#!/bin/bash
DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" >/dev/null 2>&1 && pwd )"
exec "$DIR/Bin/makensis" "$@"
```

`makensis` needs to be in the `Bin/` directory for other paths to resolve, hence why a new stub is needed if you want to conveniently run `makensis` from the root of the archive.

## The build script
Everything mentioned above can be pieced together into a buildscript to create a custom NSIS build for Linux, using the official releases for everything but replacing makensis with a custom built one for Linux.

The canonical source of this script is currently in the [Principia source repository](https://github.com/Bithack/principia/blob/master/packaging/nsis-custom.sh). Also useful to check what the latest NSIS version is on [the NSIS website](https://nsis.sourceforge.io/Main_Page) if you are reading this in the future, and update `NSIS_VER` and `NSIS_TAG` accordingly.

```bash
#!/bin/bash
set -e

# This should be built on a version of Debian/Ubuntu no newer than what is used in CI.
#
# Packages:
# apt install git g++ scons curl unzip zlib1g-dev --no-install-recommends

NSIS_VER=3.13
NSIS_TAG=v313

# if /tmp/nsis-custom/ directory exists, remove it
if [ -d /tmp/nsis-custom ]; then
	rm -rf /tmp/nsis-custom
fi

mkdir -p /tmp/nsis-custom
cd /tmp/nsis-custom

# if nsis/ directory does not exist, download NSIS and extract it there
curl -L -o /tmp/nsis-$NSIS_VER.zip http://downloads.sourceforge.net/project/nsis/NSIS%203/$NSIS_VER/nsis-$NSIS_VER.zip

unzip /tmp/nsis-$NSIS_VER.zip -d /tmp/nsis-$NSIS_VER
mv /tmp/nsis-$NSIS_VER/nsis-$NSIS_VER nsis

git clone --depth 1 --branch $NSIS_TAG https://github.com/NSIS-Dev/nsis src

cd src

scons -j8 SKIPSTUBS=all SKIPPLUGINS=all SKIPUTILS=all SKIPMISC=all NSIS_CONFIG_CONST_DATA_PATH=no PREFIX=../nsis/Bin/ install-compiler

cd ../nsis
rm -rf makensis.exe makensisw.exe NSIS.chm NSIS.exe \
	Bin/*.exe Bin/*.dll Bin/*.bin Docs Examples

# write a shell script "makensis" in the root that runs Bin/makensis
echo '#!/bin/bash' > makensis
echo 'DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" >/dev/null 2>&1 && pwd )"' >> makensis
echo 'exec "$DIR/Bin/makensis" "$@"' >> makensis
chmod +x makensis

cd ..
tar -czf nsis-custom-$NSIS_VER.tar.gz nsis
```
