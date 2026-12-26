# FS-GM-Expander

**FS-GM-Expander** is a 16-channel multitimbral General MIDI SoundFont (`.sf2` / `.sf3`) synthesizer plugin for Linux (LV2, VST3 & Standalone) built with **JUCE** and **FluidSynth 2.x**.

Designed like a classic 19" hardware GM/GS sound module, it combines an immediate 16-channel rack overview on the left with a switchable **Channel Inspector** and **Global FX & Synth Engine** panel on the right.

## Screenshots

### 16-Channel Rack & Channel Inspector
![FS-GM-Expander – Channel Inspector](docs/screenshot-channel.png)

### Global FX & Synthesis Engine (`All->Aux` Multi-Out Mode Active)
![FS-GM-Expander – Global FX & Synth Engine](docs/screenshot-fx.png)

---

## Features

- **16 Multitimbral MIDI Channels**:
  - Per-channel MIDI activity LED, Mute (`M`), Solo (`S`), Bank/Preset selector (`<` / `>`), and Volume (`CC 7`) directly in the left rack.
  - Dedicated **Channel Inspector** for each channel (`CH 01`–`16`):
    - **Mode & Routing**: Switch between `Melodic` and `Drum` mode (Bank 128) on any channel; route individual channels either to `Master (Out 1/2)` or to their dedicated stereo `Aux CH 01–16` bus.
    - **Stereo, Expression & FX Sends**: Pan (`CC 10`), Expression (`CC 11`), Reverb Send (`CC 91`), Chorus Send (`CC 93`).
    - **Pitch & Performance**: Coarse Transpose (`-48..+48 st`), Fine Tune (`-99..+99 ct`), Pitch Bend Range (`0..24 st`), independent `Poly` / `Mono` voice mode, Portamento / Glide Time (`CC 5` / `CC 65`), and per-channel Resampling Interpolation (`None`, `Linear`, `4th Order`, `Sinc 11th`, `Sinc 17th`).
    - **Sound Shaping (Filter & Amp Envelope Offsets)**: Real-time SoundFont 2 generator offsets for Filter Cutoff (`CC 74`), Filter Resonance (`CC 71`), Attack (`CC 73`), Decay (`CC 75`), and Release (`CC 72`).
- **17 Stereo Output Buses (34 Audio Channels)**:
  - **Bus 0 (`Master`, Out 1/2)**: Carries all channels routed to Master plus the global Reverb and Chorus stereo returns.
  - **Buses 1–16 (`Aux CH 01` .. `Aux CH 16`, Out 3/4 .. 33/34)**: Individual dry stereo outputs for DAW multi-track mixing (e.g. in REAPER), with a one-click `All->Aux` routing toggle in the top bar.
- **Global FX & Synthesis Engine**:
  - Built-in FluidSynth Reverb (Room Size, Damping, Stereo Width, Level) and Chorus (Voices, Speed, Depth, Sine/Triangle Waveform, Level).
  - Adjustable max polyphony (`16`–`512` voices), automatic host sample-rate adaptation (proper resampling for 44.1 kHz SoundFonts in 48 kHz / 96 kHz DAW sessions), real-time voice counter, DSP load readout, and Master Stereo Peak Meter with clickable Clip indicator.
- **Workflow & Persistence**:
  - Remembers the last used SoundFont file and folder across sessions and provides a `<` [Folder SoundFont Dropdown] `>` switcher in the top bar.
  - Built-in `Test Note` audition button (plays a C-major triad on melodic channels or Kick/Snare/Hi-Hat on drum channels).
  - Full DAW state serialization (`getStateInformation` / `setStateInformation`), GM1/GM2/GS/XG Bank Select + Program Change support, and GM/GS SysEx support.
  - In Standalone mode, creates a dedicated ALSA Sequencer MIDI input node (`FS-GM-Expander`) visible in `qpwgraph` alongside standard JUCE MIDI inputs.

---

## Formats

- LV2 (Linux — recommended for DAWs when using MIDI Program Changes)
- VST3 (Linux)
- Standalone (Linux)

---

## Downloads & Installation

Prebuilt Linux (`x86_64`) binaries are available on the [Releases](https://github.com/HagenBarz/FS-GM-Expander/releases) page as a `.zip` archive with a matching `.sha256` checksum file.

### Runtime Requirements

- Linux `x86_64` (built on Ubuntu 24.04)
- **FluidSynth** runtime library installed on the system (`libfluidsynth3` on Debian/Ubuntu, `fluidsynth` on Arch/Fedora)
- Any General MIDI SoundFont (`.sf2` / `.sf3`)

### Linux (`x86_64`)

```bash
unzip FS-GM-Expander-vX.Y.Z-linux-x86_64.zip
cd FS-GM-Expander-vX.Y.Z-linux-x86_64
./install.sh
```

Supports `--vst3-only`, `--lv2-only`, `--uninstall`, and `sudo ./install.sh --system`.

Manual plugin folders:
- **VST3:** `~/.vst3/Haba the Jut/`
- **LV2:** `~/.lv2/`
- **Standalone:** `~/.local/bin/FS-GM-Expander`

### Verifying Checksums

```bash
sha256sum -c FS-GM-Expander-vX.Y.Z-linux-x86_64.sha256
```

---

## Building from Source (Linux)

### Dependencies

- CMake 3.22+
- A C++17 compiler (GCC or Clang)
- `pkg-config`
- **FluidSynth** development libraries (`libfluidsynth-dev` / `fluidsynth`)
- **JUCE 9** (fetched automatically via CMake `FetchContent`, or pass a local checkout via `-DJUCE_DIR=/path/to/JUCE`)
- Standard Linux audio/GUI development libraries (`libasound2-dev`, `libfreetype-dev`, `libfontconfig1-dev`, X11 dev packages)

### CMake (Recommended)

Configure and build (Release):

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --parallel
```

The built plugins are written to `build/FSGMExpander_artefacts/Release/`. To automatically copy plugins to your plugin directories after building (including VST3 into `~/.vst3/Haba the Jut/`), add `-DPLUGIN_COPY_AFTER_BUILD=ON`.

---

## Credits & Third-Party Libraries

All plugin source code in `Source/` was written specifically for **FS-GM-Expander**, building upon the following open-source libraries and SDKs:

- **[FluidSynth](https://www.fluidsynth.org/) ([GitHub](https://github.com/FluidSynth/fluidsynth))**  
  Real-time SoundFont 2/3 software synthesizer engine originally created by Peter Hanappe and maintained by Element Green, Tom Moebert, and the FluidSynth development team.  
  *License: GNU Lesser General Public License v2.1 or later (LGPL-2.1+).*

- **[JUCE Framework](https://juce.com/) ([GitHub](https://github.com/juce-framework/JUCE))**  
  Cross-platform C++ audio plugin and GUI framework by Raw Material Software Limited.  
  *License: GNU General Public License v3.0 (GPL-3.0) / JUCE Commercial License.*

- **[Steinberg VST3 Interface](https://www.steinberg.net/)**  
  VST is a registered trademark of Steinberg Media Technologies GmbH.

---

## License

Because this project uses the open-source edition of the **JUCE** framework alongside **FluidSynth** (LGPL-2.1+), it is distributed under the **[GNU General Public License v3.0 (GPL-3.0)](LICENSE)**.

---

## Author

**Hagen Barz** – [hagenbarz.de](https://hagenbarz.de)
