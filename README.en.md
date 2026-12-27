<p align="center">
  <a href="https://github.com/JugoLoco/Perfect-Stems-App/releases/latest"><img src="imagenes/encabezado.png" alt="Perfect Stems: one recording goes in and comes out as separate tracks" width="100%"></a>
</p>

<h3 align="center">Split a song or a drum recording into tracks without leaving your DAW</h3>

<p align="center">
  A free VST3 plugin for Windows. It runs on your PC: your audio is never uploaded.
</p>

<p align="center">
  <a href="https://github.com/JugoLoco/Perfect-Stems-App/releases/latest"><img src="imagenes/download.png" alt="Download for Windows" height="54"></a>
  &nbsp;
  <a href="https://cafecito.app/jugoloco"><img src="imagenes/coffee.png" alt="Buy me a coffee" height="54"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20and%2011-5ce1ff?style=flat-square&labelColor=0d1233" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/format-VST3-c58bff?style=flat-square&labelColor=0d1233" alt="VST3 format">
  <img src="https://img.shields.io/badge/version-1.0-6bffb8?style=flat-square&labelColor=0d1233" alt="Version 1.0">
  <img src="https://img.shields.io/badge/price-free-ffc857?style=flat-square&labelColor=0d1233" alt="Free">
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

1. **Download the `.exe` installer** from the [latest release](https://github.com/JugoLoco/Perfect-Stems-App/releases/latest).
2. **Close your DAW and run the installer.** The plugin goes to the folder where programs look for VST3 plugins.
3. **Open your DAW and add Perfect Stems to a track.** The first time, you choose which models to download and where to keep them.

> [!IMPORTANT]
> Windows will say it doesn't recognize the program, because it has no paid signature. Download it only from this page, compare its SHA-256 with the published one, then choose **More info** and **Run anyway**.

You need 64-bit Windows 10 or 11, a DAW that supports VST3, and 1.5 to 4 GB of disk space. A DirectX 12 GPU is recommended. Without one it uses the CPU, which is much slower. It uses the internet to download the models and to look for new versions.

### Updates

When you open your DAW, and once a day, Perfect Stems checks this page for a new version. If there is one, it downloads it, checks that it is genuine and installs it when you close your DAW, replacing the old one. Windows may ask for permission. It doesn't touch your projects, tracks or models, and it doesn't send your audio or any of your data. To turn it off, click the JugoLoco logo and untick **Actualizarse sola**.

> [!NOTE]
> Perfect Stems is tested in Cubase 15 on Windows. Other DAWs that support VST3 should work but have not been tested. Hi-hat and cymbals still bleed into each other a little.

## Rights and credits

© 2026 JugoLoco. All rights reserved. Perfect Stems is free to use. The program and its code may not be modified, sold or republished without permission. It comes with no warranty.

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
