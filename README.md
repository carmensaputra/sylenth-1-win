<h1 align="center">Sylenth 1 - Software Synthesizer Plugin on Windows 10/11</h1>

<p align="center"><i>Sylenth 1 is a virtual analog synthesizer plugin built for VST hosts on Windows. The Windows build ships as a 32-bit and 64-bit VST2/VST3 DLL that loads into a DAW and exposes dual oscillator banks, four LFOs, and a modulation matrix.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-1f6feb?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Sylenth 1 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://carmensaputra.github.io/sylenth-1-win/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Overview

Sylenth 1 is a subtractive synthesizer plugin that runs inside a VST-compatible host on Windows. The installer places the plugin binaries in the system VST folders and registers a standalone settings directory so that presets, skins, and license data persist across host restarts. All sound generation happens inside the host process; the plugin does not open network ports or spawn background services.

On Windows the product occupies the standard plugin loading path: the host scans the VST2 and VST3 directories, the DLL is loaded into the audio thread, and the plugin reads and writes its state under the user profile. The user chooses the host application, the plugin format, and the preset bank location. The installer pre-configures the default VST search paths, the shared preset folder, and the license file location.

## Capabilities

* Loads as a VST2 or VST3 DLL into any compatible Windows host and reports its parameters to the host automation system.
* Runs two oscillator banks with 16 voices of polyphony per instance and applies unison detune per voice.
* Provides four LFOs with selectable waveforms, sync modes, and free-running or host-locked timing.
* Routes modulation sources to destinations through a matrix with 10 assignable slots per patch.
* Ships a preset browser that reads `.fxp` and `.fxb` files from the shared preset directory under `%PROGRAMDATA%`.
* Exposes a MIDI learn mode that binds incoming CC messages to front-panel controls and stores the mapping in the patch.
* Writes crash and load diagnostics to a per-user log file that the host can read after a failed plugin scan.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz |
| RAM | 4 GB | 8 GB |
| GPU | Any DirectX 9 capable adapter | Discrete GPU with 1 GB VRAM |
| Storage | 250 MB free | 500 MB free on SSD |
| Host | VST2 or VST3 compatible DAW | 64-bit DAW with VST3 support |

## Engine Comparison

| Engine mode | Voices | Unison voices per note | CPU load (single note, 44.1 kHz) | When to pick |
|-------------|--------|------------------------|----------------------------------|--------------|
| Polyphonic | 16 | 1 to 8 | 2 to 6 percent of one core | Pads, chords, and layered leads |
| Mono legato | 1 | 1 to 8 | 1 to 3 percent of one core | Bass lines and solo leads with glide |
| Mono retrigger | 1 | 1 to 8 | 1 to 3 percent of one core | Percussive plucks and stabs |
| Unison stack | 16 | 8 fixed | 8 to 20 percent of one core | Wide supersaws and stacked chords |

Pick polyphonic mode when the patch needs overlapping notes, mono legato when glide between notes matters, and unison stack when the sound depends on eight detuned voices per note and CPU headroom allows it.

## Configuration Reference

Sylenth 1 keeps its runtime state under the user profile and its shared presets under the machine-wide data directory.

| Path | Purpose |
|------|---------|
| `%PROGRAMDATA%\Sylenth1\Presets` | Shared factory and user preset banks (`.fxp`, `.fxb`) |
| `%PROGRAMDATA%\Sylenth1\Skins` | Installed GUI skin files and bitmap assets |
| `%APPDATA%\Sylenth1\settings.ini` | Per-user plugin settings, MIDI learn map, and last patch |
| `%LOCALAPPDATA%\Sylenth1\Cache` | Waveform and preset index cache rebuilt on host scan |
| `%LOCALAPPDATA%\Sylenth1\Logs` | Plugin load, scan, and crash diagnostics |
| `%PROGRAMFILES%\VstPlugins` | Default 64-bit VST2 install target written by the installer |

## Everyday Usage

* Open the plugin in the host, click the preset arrows in the top bar, and step through banks until a patch loads.
* Right-click any knob and pick MIDI Learn, then move a hardware controller to bind that CC to the parameter.
* Switch the voice mode selector from Poly to Mono Legato to add glide to a lead patch.
* Drag a `.fxp` file onto the preset browser panel to import a single patch into the current bank.

## FAQ

### How do I load Sylenth 1 into a DAW that only scans a custom VST folder?

Copy or move the Sylenth 1 DLL from the default install path into the folder your DAW scans, then trigger a rescan in the host. The plugin reads its presets and settings from the shared data directories regardless of where the DLL sits.

### Can I move the preset bank to a different drive?

Yes. Point the preset location setting in the plugin options to the new folder and copy the `.fxp` and `.fxb` files there. The plugin writes future saves to the configured path and leaves the original factory bank read-only.

### Why does the plugin show zero voices on the voice counter when the host is idle?

The counter reflects active voices only. It returns to zero once all notes are released and the envelopes finish their release stage. A stuck counter usually means the host is holding a sustain or note-off message.

### Does the VST3 build share presets with the VST2 build?

Yes. Both formats read the same shared preset directory under `%PROGRAMDATA%`, so a patch saved from one format appears in the other after a preset rescan.

## Notes

Sylenth 1 is a trademark of LennarDigital. This page describes the Windows build and the plugin paths it uses. File locations and behavior are tied to the published installer version and may shift between releases.