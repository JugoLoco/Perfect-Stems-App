<p align="center">
  <a href="https://github.com/JugoLoco/Perfect-Stems-App/releases/latest"><img src="imagenes/encabezado.png" alt="Perfect Stems: one recording goes in and comes out as separate tracks" width="100%"></a>
</p>

<h3 align="center">Split a song or a drum recording into tracks without leaving your DAW</h3>

<p align="center">
  A free VST3 plugin for Windows, Linux and Mac. It runs on your computer: your audio is never uploaded.
</p>

<p align="center">
  <a href="https://github.com/JugoLoco/Perfect-Stems-App/releases/latest"><img src="imagenes/download.png" alt="Download" height="54"></a>
  &nbsp;
  <a href="https://cafecito.app/jugoloco"><img src="imagenes/coffee.png" alt="Buy me a coffee" height="54"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/for-Windows%2C%20Linux%20and%20Mac-5ce1ff?style=flat-square&labelColor=0d1233" alt="For Windows, Linux and Mac">
  <img src="https://img.shields.io/badge/format-VST3-c58bff?style=flat-square&labelColor=0d1233" alt="VST3 format">
  <img src="https://img.shields.io/badge/version-1.0-6bffb8?style=flat-square&labelColor=0d1233" alt="Version 1.0">
  <img src="https://img.shields.io/badge/price-free-ffc857?style=flat-square&labelColor=0d1233" alt="Free">
</p>

<p align="center">
  <a href="#what-it-separates">What it separates</a> ·
  <a href="#install">Install</a> ·
  <a href="#what-has-been-tested">Tested</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="#versions">Versions</a> ·
  <a href="#rights-and-credits">Credits</a>
</p>

<p align="center"><a href="README.md">Español</a> · The plugin's window is in Spanish for now.</p>

<p align="center">
  <img src="imagenes/pistas.png" alt="The Perfect Stems window with a drum recording split into seven tracks, each with its audio and MIDI" width="860"><br>
  <sub>Drums recorded with an overhead microphone, split by piece. The green marks are the hits it turned into MIDI.</sub>
</p>

## What it separates

| Full song | Drums only |
|---|---|
| Vocals | Kick |
| Guitars and bass | Snare |
| Piano and organ | Each tom on its own |
| Winds, such as sax and trumpet | Hi-hat |
| Drums, also by piece | Cymbals |

## Features

- **Drum MIDI:** one note per hit, with its velocity and General MIDI note, for sampling or replacing.
- **Same format as your original:** .wav tracks with the same bit depth, sample rate and length.
- **Finds the audio by itself:** it locates the track's file in your project without playing it.
- **All of it or a section:** mark on the waveform what to use and what to keep silent.
- **No length limit:** it works in parts. If you stop it or the power goes out, it picks up from there.
- **Less reverb:** keep it, reduce it gently or take most of it out.
- **GPU, CPU or both:** it picks what is fastest on your PC, and rests when the GPU gets hot.
- **Updates itself:** it downloads the new version, checks that it is genuine and installs it when you close your DAW. You can turn this off.

## How to use it

1. **Put Perfect Stems on the track** you want to split. It finds the audio by itself.
2. **Pick Tema completo (full song) or Batería sola (drums only)** and press **Separar**.
3. **Bring the tracks into your project:** drag them in, or press **Enviar a Cubase** in Cubase.

## Install

Everything is in the [latest release](https://github.com/JugoLoco/Perfect-Stems-App/releases/latest). Pick the file for your system:

| System | File |
|---|---|
| **Windows** | `Perfect-Stems-1.0.0.exe` |
| **Linux** | `Perfect-Stems-1.0.0-linux-x86_64.run` |
| **Mac** | `Perfect-Stems-1.0.0-mac.pkg` |

> [!NOTE]
> Windows, Linux and Mac have been tested. What is still unchecked on each one is in [What has been tested](#what-has-been-tested).

### Windows

1. **Download the `.exe` installer.**
2. **Close your DAW and run the installer.** The plugin goes to the folder where programs look for VST3 plugins.
3. **Open your DAW and add Perfect Stems to a track.** The first time, you choose which models to download and where to keep them.

> [!IMPORTANT]
> Windows will say it doesn't recognize the program, because it has no paid signature. Download it only from this page, compare its SHA-256 with the published one, then choose **More info** and **Run anyway**.

### Linux

1. **Download the `.run` file** and close your DAW.
2. **Open a terminal** in that folder and run:
   ```
   sh Perfect-Stems-1.0.0-linux-x86_64.run
   ```
3. **Open your DAW and add Perfect Stems to a track.** The first time, you choose which models to download.

It goes to your user's `.vst3` folder and doesn't ask for an administrator password. In Reaper, **Enviar a Reaper** adds the tracks in the right place. In other DAWs, drag them in. To remove it, run the same command with `--sacar` at the end.

### Mac

1. **Download the `.pkg` file,** close your DAW and open it. Your Mac will say Apple couldn't verify it, because it has no paid Apple signature. Close that message.
2. **Open System Settings, Privacy & Security,** and click **Open Anyway**. The button is there for about an hour, and your Mac may ask for your password. Do this only if you downloaded the file from this page.
3. **Follow the installer.** The plugin goes to your user's plug-in folder.
4. **Open your DAW and add Perfect Stems to a track.** Logic and GarageBand don't support VST3.

To remove it, delete `Perfect Stems.vst3` from `~/Library/Audio/Plug-Ins/VST3`.

### Requirements

- **Windows:** 64-bit Windows 10 or 11.
- **Linux:** 64-bit (x86_64) Ubuntu 22.04, Debian 12, Fedora 36 or newer.
- **Mac:** macOS 13 or newer, Apple silicon or Intel.

You also need a DAW that supports VST3 and 1.5 to 4 GB of disk space. A GPU is recommended: DirectX 12 on Windows, Vulkan on Linux, or Apple silicon with macOS 14. Without one it uses the CPU, which is much slower. It uses the internet to download the models and to look for new versions.

### Updates

When you open your DAW, and once a day, Perfect Stems checks this page for a new version. If there is one, it downloads it, checks that it is genuine and installs it when you close your DAW, replacing the old one. Windows may ask for permission. It doesn't touch your projects, tracks or models, and it doesn't send your audio or any of your data. To turn it off, click the JugoLoco logo and untick **Actualizarse sola**.

## What has been tested

| System | Tested | Not tested yet |
|---|---|---|
| **Windows** | Cubase 15 | Other DAWs |
| **Linux** | On Ubuntu 24.04, using the CPU: Steinberg's official VST3 validator, the window, separating, dragging, saving, installing, updating and removing | Dry vocals, the graphics card and each DAW, Reaper included |
| **Mac** | On macOS 15, with Apple silicon and with Intel: Steinberg's official VST3 validator, the window, separating a drum recording, installing and updating | Each DAW, Cubase and Reaper included, the other models and other macOS versions |

Hi-hat and cymbals still bleed into each other a little. If something doesn't work, [open an issue](https://github.com/JugoLoco/Perfect-Stems-App/issues) and attach the log.

## Privacy

- **Your audio never leaves your computer.** There are no accounts, ads or statistics.
- **The internet is used for two things:** downloading the models from where their authors published them, and checking this page for a new version.

## Versions

| Version | Date | What it brings |
|---|---|---|
| **1.0** | December 28, 2026 | First public version, for Windows, Linux and Mac |

The details of each one and its SHA-256 hashes are in [Releases](https://github.com/JugoLoco/Perfect-Stems-App/releases).

## Rights and credits

© 2026-2027 JugoLoco. All rights reserved. Perfect Stems is free to use. The program and its code may not be modified, sold or republished without permission. It comes with no warranty.

**The separation models belong to other authors and do not come with the program.** The plugin downloads them from where they were published:

- **Main, BS-RoFormer SW:** shared by jarredou. Network by lucidrains and ByteDance. From [intersect-stem-models](https://github.com/tucktuckg00se/intersect-stem-models).
- **Drums, DrumSep:** by aufr33 and jarredou. Network by KUIELab. From [mdxnet-infer](https://github.com/openmirlab/mdxnet-infer), by openmirlab.
- **Winds and organ, MVSep Mega 53:** by Roman Solovyev (ZFTurbo) and MVSep. From [intersect-stem-models](https://github.com/tucktuckg00se/intersect-stem-models).
- **Dry vocals, dereverb_room:** by anvuew, in the audiojs version. From [dereverb-room](https://huggingface.co/audiojs/dereverb-room).

**What each model allows.** The program being free does not give you permission to use the models in paid work. This is what their pages say, as seen on December 27, 2026:

| Model | Terms |
|---|---|
| **Main** | We found no published license |
| **Drums** | No license from its authors. openmirlab asks for non-commercial use only |
| **Winds and organ** | Its page does not state a license |
| **Dry vocals** | GPL-3.0 |

If you plan to use the tracks in paid work, ask the model's author for permission first.

If you are one of the authors and want something changed, [open an issue](https://github.com/JugoLoco/Perfect-Stems-App/issues).

VST and Cubase are trademarks of Steinberg Media Technologies GmbH, which is not involved in this project.

## Support

Perfect Stems is free for everyone and runs on donations. They go to this program, not to the models, which belong to their authors and are free too: [buy me a coffee](https://cafecito.app/jugoloco).
