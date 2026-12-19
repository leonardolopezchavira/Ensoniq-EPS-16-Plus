# Ensoniq EPS-16 Plus — Standalone Application (fork)

This is a fork of [mardlib/Ensoniq-EPS-16-Plus](https://github.com/mardlib/Ensoniq-EPS-16-Plus),
Martin Sovinz's hardware-level emulation of the Ensoniq EPS-16 Plus sampler as
an Audio Unit and VST3 instrument.

**This fork adds a standalone desktop application**, so the EPS-16 Plus can be
played without a DAW, on **macOS, Windows and Linux**. It runs the same
emulator and front panel as the plug-in, inside JUCE's standalone host.

Everything else (the emulator itself, the plug-ins, their features, the
release history, known limitations, technical documentation and credits) comes
from the upstream project and is documented there. **For anything not covered
on this page, see the
[upstream README](https://github.com/mardlib/Ensoniq-EPS-16-Plus#readme).**
The files in [`docs/`](docs/) are upstream's technical documentation, kept
unchanged.

![EPS-16 Plus panel and keyboard](docs/images/eps16-plus-vst3-panel-keyboard.png)

## What this fork changes

| Area | Change |
| --- | --- |
| Standalone app | New `Standalone` build of the instrument, enabled by the `EPS16_BUILD_STANDALONE` CMake option (on by default). |
| Linux | The build now works on Linux and produces only the standalone application (AU/VST3 are still macOS/Windows only). |
| Packaging | New `eps16_standalone_package` target ([`vst3/PackageStandalone.cmake`](vst3/PackageStandalone.cmake)) creates a ready-to-use ZIP for each platform with an empty `EPS_files` folder, install notes and licence notices. On macOS the app is ad-hoc signed. |
| CI | New [`Standalone app`](.github/workflows/standalone.yml) GitHub Actions workflow builds and packages macOS universal, Windows x64 and Linux x64 on every push, and attaches the ZIPs to a release when a `v*` tag is pushed. |
| ROM/OS file lookup | The standalone app also searches beside itself and in a per-user folder (see below). **Plug-in too:** on macOS the AU `Components/EPS_files` folders are now searched, and on Windows `C:\Program Files\Common Files\VST3\EPS_files`. |
| Keyboard shortcuts | **Plug-in too:** the experimental Ctrl+1 … Ctrl+0 shortcuts (CMD + numbered page key) now work on Windows and Linux. JUCE reports Ctrl as the command key there, so they previously never fired. |
| Sampling | The app asks for microphone permission on macOS, so the EPS can sample from an audio input. |

The emulator core and the AU/VST3 behaviour are otherwise identical to
upstream.

## Getting the app

There are no tagged releases in this fork yet. To download a build:

1. Open the repository's **Actions** tab.
2. Choose the **Standalone app** workflow and open the latest successful run.
3. Download the artifact for your system:
   `Ensoniq-EPS-16-Plus-Standalone-macOS` (universal: Apple Silicon and
   Intel, macOS 10.13+), `…-Windows` (x64) or `…-Linux` (x64).

You need to be signed in to GitHub to download Actions artifacts, and GitHub
keeps them for 90 days.

## Installing

**macOS.** Unpack the ZIP and copy `Ensoniq EPS-16 Plus.app` and the
`EPS_files` folder **together** into `/Applications` (or any folder, as long
as they stay side by side). The app is ad-hoc signed but not notarized, so the
first time you open it, right-click it and choose **Open**, or run:

```sh
xattr -dr com.apple.quarantine "/Applications/Ensoniq EPS-16 Plus.app"
```

**Windows.** Unpack the folder anywhere (for example
`C:\Program Files\Ensoniq EPS-16 Plus\`) and keep `Ensoniq EPS-16 Plus.exe`
next to `EPS_files`. SmartScreen may warn because the program is unsigned:
choose **More info → Run anyway**. ASIO is not included; use WASAPI or
DirectSound.

**Linux.** Keep the executable next to `EPS_files` and run it. ALSA is
required.

## ROM, KPC and OS files

The app needs the same files as the plug-in. Firmware and OS images are
copyrighted and are **not included**; add your own legally obtained copies:

```text
eps16plus-rom.bin   combined 128 KiB U28/U27 main ROM
eps16plus-kpc.bin   32 KiB KPC 2.33 EPROM
EPS130OS.img        819,200-byte EPS-16 Plus OS disk
```

The other names and formats that upstream accepts (the two 64 KiB 1.00F split
ROMs under any filename, `EPS130OS.hfe`, the original KPC filename) work here
too.

The app checks the following `EPS_files` folders in this order. For each file,
it uses the first folder that has it:

1. **Beside the app**: next to `Ensoniq EPS-16 Plus.app` on macOS, next to the
   executable on Windows and Linux.
2. **A per-user folder:**
   - macOS: `~/Library/Application Support/Ensoniq EPS-16 Plus/EPS_files/`
   - Windows: `%APPDATA%\Ensoniq EPS-16 Plus\EPS_files\`
   - Linux: `~/.config/Ensoniq EPS-16 Plus/EPS_files/`
3. **The existing plug-in folders**, so an AU/VST3 installation is picked up
   without copying anything:
   - macOS: `~/Library/Audio/Plug-Ins/VST3/EPS_files/`,
     `~/Library/Audio/Plug-Ins/Components/EPS_files/` and their `/Library/…`
     equivalents
   - Windows: `C:\ProgramData\VST3\EPS_files\` and
     `C:\Program Files\Common Files\VST3\EPS_files\`

If you add files while the app is running, quit and restart it so the machine
starts again from reset. A successful boot normally reaches `NO INSTRUMENTS`.

## Using the app

**Audio and MIDI.** Open **Options → Audio/MIDI Settings** to choose the audio
device, sample rate, buffer size and MIDI input. MIDI notes 36–96 play the
61-key EPS keyboard, and the on-screen keyboard works too. Panel use, arrow
keys and shortcuts are the same as in the plug-in (see upstream).

**Sampling.** In **Audio/MIDI Settings**, enable the input channels and untick
**Mute audio input**. JUCE turns this on by default to prevent feedback from
a microphone into the speakers. Then use the EPS's own SAMPLE workflow. On
macOS, allow microphone access when asked.

**Saving your work.** The whole machine (instruments, sample RAM and the
mounted disk) is saved when the app quits and restored the next time it
starts. **Options** also has *Save current state…*, *Load a saved state…* and
*Reset to default state*, which starts from a cold boot.

**Differences from the plug-in:**

- There is no DAW transport, so the sequencer runs from its own internal clock
  or from incoming MIDI clock.
- Only the Main stereo output is used. The OEX-6 multi-output buses are a
  plug-in feature.

## Building

Fetch the dependencies the same way as upstream: JUCE 8 at `work/deps/JUCE`
and Musashi at `work/deps/Musashi`. CI uses JUCE `8.0.13` and Musashi commit
`313ebf1bd9f4d0d93341eb5ce21fd8a119e9dbdd`.

**macOS (universal, one build):**

```sh
cmake -S . -B work/standalone-build -G Ninja \
  -DEPS16_BUILD_VST3=ON \
  -DEPS16_JUCE_DIR="$PWD/work/deps/JUCE" \
  -DCMAKE_BUILD_TYPE=Release \
  "-DCMAKE_OSX_ARCHITECTURES=arm64;x86_64" \
  -DCMAKE_OSX_DEPLOYMENT_TARGET=10.13

cmake --build work/standalone-build --target eps16_standalone_package -j 8
```

**Windows:** use the same commands without the two `CMAKE_OSX_*` options,
with `-G "Visual Studio 17 2022" -A x64` as the generator, and add
`--config Release` to the build step.

**Linux:** use the same commands without the two `CMAKE_OSX_*` options. Only
the standalone app is built. Install the JUCE build dependencies first, for
example on Ubuntu:

```sh
sudo apt-get install ninja-build libasound2-dev libfreetype-dev \
  libfontconfig1-dev libx11-dev libxrandr-dev libxinerama-dev \
  libxcursor-dev libxext-dev libgl1-mesa-dev
```

The package is written to
`work/standalone-build/standalone-package/Ensoniq-EPS-16-Plus-<version>-Standalone-<platform>.zip`.

The standalone build does not change upstream's AU/VST3 build or packaging
targets. To build the plug-ins, follow the
[upstream build instructions](https://github.com/mardlib/Ensoniq-EPS-16-Plus#build).
Pass `-DEPS16_BUILD_STANDALONE=OFF` to leave the app out.

## Staying in sync with upstream

This fork tracks upstream's `vst3-prototype` branch. Emulator fixes and
plug-in releases come from upstream; please report emulator issues there.
Issues specific to the standalone app belong in this fork.

## License and credits

The emulator is © 2026 Martin Sovinz and contributors. This fork's additions
are released under the same licence: the **GNU Affero General Public License,
version 3 only** (`AGPL-3.0-only`). See [LICENSE](LICENSE). JUCE is used under
its AGPLv3 option.

Third-party components keep their own licences and notices. See
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the
[upstream credits](https://github.com/mardlib/Ensoniq-EPS-16-Plus#credits-and-third-party-work).
The licence grants no rights to Ensoniq ROMs, KPC firmware, operating-system
images or trademarks.
