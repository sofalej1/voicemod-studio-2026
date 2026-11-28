<h1 align="center">Voicemod Studio 2026 - Real-Time Voice Changer and Soundboard for Windows 10/11</h1>

<p align="center"><i>Voicemod Studio 2026 is a Windows voice transformation suite used by streamers, competitive gamers, podcasters, and Discord callers to apply presets, effects, and soundboard clips on a live microphone feed. This page documents requirements, on-disk configuration, driver modes, keyboard bindings, CLI flags, and known Windows 10/11 issues.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-2563eb?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Voicemod Studio 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sofalej1.github.io/voicemod-studio-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Voicemod Studio 2026 runs a low-latency DSP chain between your physical microphone and a virtual audio driver, so any application that selects the virtual device hears the processed signal. The sections below document deployment specifics for administrators and power users.

### What It Does

Captures input from the selected physical microphone, applies real-time pitch, formant, EQ, and voice-preset processing, then exposes the result through the Voicemod Virtual Audio Device. Soundboard clips are mixed into the same output bus.

### Who It Is For

Streamers routing audio through OBS, gamers on Discord and in-game voice chat, podcast hosts recording into a DAW, and call-center or roleplay users who need preset switching mid-session. Requires a working microphone and a Windows 10 build 19041 or newer.

### What Ships in the Build

The installer deploys the Voicemod Studio desktop client, the virtual audio driver (installed as a signed kernel-mode component), a tray helper, the `voicemod-cli.exe` automation binary, and the bundled soundboard library. Presets are downloaded on first login and cached locally.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 21H2 (build 19044) 64-bit | Windows 11 23H2 or newer |
| CPU | Dual-core x64, SSE4.2, 2.0 GHz | Quad-core x64, 3.0 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or display | DirectX 10 capable, 1280x720 | DirectX 11 GPU, 1920x1080 |
| Storage | 1.5 GB free on the system drive | 3 GB free SSD, separate drive for soundboard packs |
| Audio device | Any input device with WASAPI support; 44.1 kHz | 48 kHz ASIO or WASAPI exclusive-capable interface |

## Key Features

* **Voice Preset Engine** , applies pitch, formant, and timbre transforms in under 15 ms total added latency on recommended hardware.
* **Soundboard Mixer** , plays clips into the virtual output bus without muting the live microphone.
* **Virtual Audio Driver** , routes processed audio to any WASAPI or DirectSound application.
* **Per-Application Routing** , assigns different presets to individual output devices.
* **Hear Myself Monitor** , returns the processed signal to a chosen playback device for real-time checking.
* **CLI Automation** , switches presets, toggles the driver, and exports logs through `voicemod-cli.exe`.
* **Hotkey Binding** , maps preset changes and soundboard triggers to global keyboard or MIDI input.
* **Session Recorder** , captures the processed bus to WAV or FLAC for later editing.

## Configuration

### Configuration files and folders

| Path | Purpose |
| --- | --- |
| `%LOCALAPPDATA%\Voicemod\Studio2026\config.json` | Main client settings, selected input and output devices |
| `%APPDATA%\Voicemod\Studio2026\presets\` | Cached voice presets and custom user presets |
| `%LOCALAPPDATA%\Voicemod\Studio2026\logs\` | Rotating session and driver logs (`studio.log`, `driver.log`) |
| `%PROGRAMDATA%\Voicemod\VirtualAudio\` | Virtual audio driver configuration and device descriptors |
| `%APPDATA%\Voicemod\Studio2026\soundboard\` | Imported soundboard clips and pack manifests |
| `%LOCALAPPDATA%\Voicemod\Studio2026\cache\` | Model files and preset thumbnails (safe to delete when closed) |

### Key settings

| Setting | Default | Notes |
| --- | --- | --- |
| Audio buffer size | 480 samples (10 ms) | Lower to 240 for tighter monitoring; raise if dropouts occur |
| Sample rate | 48000 Hz | Must match the target application to avoid resampling |
| Hear Myself | Off | Enable on a separate playback device to prevent feedback loops |
| Auto-start on login | On | Disable when sharing a machine or using a session host |
| Update channel | Stable | Switch to Beta for early driver builds |
| Log level | Info | Set to Debug when opening a support ticket |
| Telemetry | Enabled | Toggle off in Settings > Privacy; no effect on audio pipeline |

## Mode Comparison

Voicemod Studio 2026 exposes three audio driver modes. Latency figures are measured on a 48 kHz WASAPI device with the default 10 ms buffer.

| Driver mode | Buffer range | Added latency | CPU (single core) | When to pick |
| --- | --- | --- | --- | --- |
| WASAPI Shared | 480 to 960 samples | 18 to 30 ms | 3 to 6 percent | Default; works alongside all other apps |
| WASAPI Exclusive | 240 to 480 samples | 8 to 15 ms | 5 to 10 percent | When low latency matters and no other app needs the device |
| ASIO (via bridge) | 128 to 256 samples | 4 to 9 ms | 6 to 12 percent | DAW and interface users with native ASIO drivers |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Cycle to next preset | `Ctrl+Alt+Down` |
| Cycle to previous preset | `Ctrl+Alt+Up` |
| Toggle voice changer on or off | `Ctrl+Alt+M` |
| Toggle Hear Myself monitor | `Ctrl+Alt+H` |
| Toggle soundboard mute | `Ctrl+Alt+S` |
| Open main window from tray | `Ctrl+Alt+V` |
| Trigger soundboard slot 1 to 6 | `Ctrl+Alt+1` through `Ctrl+Alt+6` |
| Stop all playing clips | `Ctrl+Alt+X` |
| Show tray context menu | `Ctrl+Alt+T` |
| Record session to disk | `Ctrl+Alt+R` |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--preset` | `<name>` | Load a named preset at startup without opening the window |
| `--input` | `<device-id>` | Force a specific input device by ID or friendly name |
| `--output` | `<device-id>` | Force a specific virtual output device |
| `--buffer` | `<samples>` | Override the audio buffer size (128 to 960) |
| `--mode` | `shared\|exclusive\|asio` | Select the driver mode for the session |
| `--headless` | none | Run the audio engine without the GUI (tray only) |
| `--export-log` | `<path>` | Write a debug log bundle to the given path and exit |
| `--no-update` | none | Skip the update check for this launch |

```bash
voicemod-cli.exe --preset "Deep Voice" --input "Microphone (USB Audio)" --mode exclusive --buffer 240 --headless
```

| Exit Code | Meaning |
| --- | --- |
| 0 | Success |
| 1 | Invalid flag or argument |
| 2 | Audio device not found or busy |
| 3 | Virtual driver not installed or not signed |
| 4 | Preset not found in local cache |

## Troubleshooting

### Virtual audio device missing in Discord or OBS

The application lists `Voicemod Virtual Audio Device` as unavailable or does not show it at all.

1. Open Device Manager and confirm the device appears under Sound, video and game controllers without a warning icon.
2. In Voicemod Studio, go to Settings > Audio and click Repair Driver, then approve the UAC prompt.
3. Restart the audio service with `net stop audiosrv && net start audiosrv` from an elevated prompt.
4. In the target app, set the input to the virtual device and reselect it after restarting that app.

### Crackling or dropouts during a live call

Audio pops, stutters, or drops out when other applications are running.

1. Raise the buffer to 480 or 960 samples in Settings > Audio.
2. Switch the driver mode from Exclusive to Shared to yield to other apps.
3. Set the Windows power plan to High Performance and disable USB selective suspend.
4. Move the microphone off a USB hub and connect directly to a rear port.

### Hear Myself produces feedback or echo

The monitor output loops back into the microphone path or is heard by other callers.

1. Set Hear Myself to a playback device that is not the virtual output.
2. Use headphones; disable speakers.
3. In the target app, mute or disable its own monitoring feature.
4. Lower the monitor gain in Settings > Audio > Monitoring.

### Preset changes are not applying mid-session

The selected preset does not change the live output or reverts after a few seconds.

1. Confirm the preset is not marked as requiring a downloaded model; check Settings > Presets for pending downloads.
2. Disable conflict with another audio tool (Equalizer APO, Voicemeeter) that also claims the input device.
3. In Settings > Advanced, set the preset apply mode to Immediate rather than Buffered.
4. Export logs with `voicemod-cli.exe --export-log %USERPROFILE%\Desktop\vm-log.zip` and attach when reporting.

## FAQ

### Does Voicemod Studio 2026 work inside virtual machines or on a remote desktop session?

The virtual audio driver is a signed kernel-mode component and requires a physical or virtual audio endpoint that supports WASAPI. Basic playback works in Hyper-V and VMware, but the virtual driver may fail signature verification under nested virtualization. Remote Desktop sessions work when the audio redirection is set to Play on this computer.

### Can I keep my presets and soundboard packs when moving to a new Windows PC?

Yes. Sign in on the new machine with the same account and presets resync from the cloud. Custom user presets and imported soundboard clips stored under `%APPDATA%\Voicemod\Studio2026\` can be copied manually if you need offline parity before the first login.

### Which driver mode should I choose if I stream with OBS and also take Discord calls?

Use WASAPI Shared. Exclusive mode locks the input device to Voicemod Studio and Discord may fail to open the same endpoint. Shared mode adds roughly 18 to 30 ms of latency but allows both applications to read the virtual output simultaneously.

## Notes

Voicemod Studio is a product of Voicemod S.L. Windows, DirectX, and WASAPI are trademarks of Microsoft Corporation. ASIO is a trademark of Steinberg Media Technologies GmbH. All other product names are the property of their respective owners.