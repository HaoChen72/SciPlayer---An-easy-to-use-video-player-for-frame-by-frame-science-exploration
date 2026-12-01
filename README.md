<p align="center">
  <img src="windows/assets/sciplayer_256.png" width="120" alt="SciPlayer logo">
</p>

<h1 align="center">SciPlayer</h1>

<p align="center">
  <b>The video player for looking closely.</b><br>
  Drag through any recording, of any size, and every frame follows smoothly, at full resolution.<br>
  Step frame by frame, see what changed, and measure it.<br>
  <sub>Known in Chinese as <b>盯帧王中王</b>, the king of frame-watchers.</sub>
</p>

<p align="center">
  <a href="https://github.com/HaoChen72/SciPlayer---An-easy-to-use-video-player-for-frame-by-frame-science-exploration/releases/latest"><img src="https://img.shields.io/github/v/release/HaoChen72/SciPlayer---An-easy-to-use-video-player-for-frame-by-frame-science-exploration?label=download&color=1e9bff&style=for-the-badge" alt="Download"></a>
  <img src="https://img.shields.io/badge/Windows%2011-64--bit-0078D4?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows 11, 64-bit">
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/free-non--commercial%20use-2ea44f?style=for-the-badge" alt="Free for non-commercial use"></a>
</p>

<p align="center">
  <b>English</b> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a>
</p>

<p align="center">
  <img src="docs/demo.gif" width="900" alt="Dragging the slider through a widefield recording: the frame, its relative change and the traces follow every frame"><br>
  <sub>A real widefield fluorescence recording (1200 × 1920 px, 1876 frames at 30 Hz), dragged through two stimulation responses: the frame, its relative change and the traces of two regions follow every frame.</sub>
</p>

---

## Why SciPlayer?

Ordinary video players are made for watching. When you **study** a recording, you go back and
forth over the same seconds, frame by frame, looking for the moment something starts. That is
where they struggle: dragging the slider jumps between key frames, large files take minutes to
open or do not open at all, and a small change is easy to miss.

SciPlayer is made for that kind of looking.

| | Ordinary players | SciPlayer |
|---|:---:|:---:|
| Smooth dragging through **every** frame, not just key frames | rarely | ✓ |
| Very large recordings (tens of GB, uncompressed) open at once and scrub smoothly | rarely | ✓ |
| Exact frame-by-frame stepping, forward **and back** | some | ✓ |
| Frame number and time always shown | some | ✓ |
| Relative change (dF/F) against frames you choose | ✗ | ✓ |
| Dynamic view (temporal mean subtraction + adjustable moving average) | ✗ | ✓ |
| Regions of interest with their traces over time | ✗ | ✓ |
| Export traces (CSV), views (PNG), and processed videos (MP4 / AVI) | ✗ | ✓ |
| Zoom at the mouse, original and relative change together | ✗ | ✓ |

## Who is it for?

Anyone who needs to see **exactly when and where** something happens in a video:

* 🧠 **Life sciences**: calcium and widefield imaging, functional ultrasound, time-lapse
  microscopy, behaviour and long-term monitoring videos.
* ⚙️ **Engineering and materials**: high-speed camera footage, fatigue and crack tests, sprays,
  flows, welding, process monitoring.
* 🏃 **Sports and movement**: technique and biomechanics, frame by frame.
* 🎓 **Teaching and study**: show a process step by step, and let students measure it.
* 🎬 Or simply anyone who wants a player that steps through frames properly.

## Get started in a minute

1. Download either the **Windows Installer** (`SciPlayer-<version>-Setup-x64.exe`) or the **Portable ZIP** (`SciPlayer-<version>-Portable-x64.zip`) from
   [the latest release](https://github.com/HaoChen72/SciPlayer---An-easy-to-use-video-player-for-frame-by-frame-science-exploration/releases/latest).
2. **Installer:** Run it (no Python, no MATLAB, no admin rights needed if you choose *Install just for me*). *(Not code-signed yet, so Windows SmartScreen may show "Windows protected your PC": click **More info**, then **Run anyway**.)*  
   **Portable ZIP:** Extract anywhere and double-click `SciPlayer.exe` (or `Start SciPlayer.bat` if antivirus software interferes) — no installation required.
3. Double-click a video, or drop it on the window. Drag the slider. That's it.

## Features

**Opens anything, instantly.** AVI, MP4, MOV, MKV, WMV, MPEG, WebM, MJPEG, uncompressed video,
multi-page TIFF stacks and MATLAB files. Even an 18.6 GB uncompressed recording shows its first
frame in about a tenth of a second and plays straight away, at its own frame rate, with sound.

**Smooth scrubbing at any size.** While you already watch, SciPlayer prepares the recording in
the background, and a progress bar shows how long that takes. Recordings that fit in memory are
read into it; larger ones get a light "scrubbing copy" for dragging, and the exact,
full-resolution frame takes its place as soon as you stop. Playing and stepping help the
preparation along.

**See the change.** The *relative change* view shows, beside the original, (frame − F0) / F0 in %,
with F0 the mean of baseline frames you choose. The *dynamic* view subtracts each pixel's temporal
mean across the recording (no detrending) and lets you adjust the temporal moving-average window
(default 1 = no smoothing) to highlight subtle dynamic activity. Pick the colour range and map.
Small, slow or brief changes stand out at once.

**Measure it.** Draw rectangles or freehand regions. Each gets a trace over time, under the
video, next to the whole frame's. Click a trace to jump to that moment. From the **Export** menu,
save all traces as CSV, the current view as PNG, or any processed video (Original, dF/F, Dynamic
with moving average, or side-by-side) as MP4 or AVI.

**Look closer.** Ctrl + mouse wheel zooms at the mouse, in both panels at once. Drag to move
around, double-click to see the whole frame again. Even 4000 × 3000 frames play smoothly in the
relative-change view. Brightness and contrast sliders change how the original is shown, never its
values, so the relative change, traces and exports stay exact.

**Feels like a modern app.** Dark and light themes, English, 简体中文 and 繁體中文, a draggable
split between video and traces, and file associations so a double-click opens your recordings.

<p align="center">
  <img src="docs/screenshot.png" width="900" alt="SciPlayer: a recording, its relative change, two regions of interest and their traces">
</p>

## Keyboard and mouse

| Action | How |
|---|---|
| One frame back / forward | ← / → (Shift: 10 frames) |
| Scroll through frames | Mouse wheel |
| Zoom at the mouse | Ctrl + mouse wheel |
| Whole frame again | Double-click, or Ctrl + 0 |
| Play / pause | Space |
| First / last frame | Home / End |
| Jump to a moment | Click a trace |
| Open a file | Ctrl + O, or drop it on the window |
| Cancel drawing a region | Esc or right-click |
| Brightness / contrast back to 0 | Double-click its slider |

## Three versions

| | |
|---|---|
| [**SciPlayer for Windows — Installer**](windows/) (2.2.0) | Self-contained Windows 11 (64-bit) installer (`SciPlayer-2.2.0-Setup-x64.exe`) with Start menu entry and file associations. Needs no Python or MATLAB. See the [Windows README](windows/README.md). |
| [**SciPlayer for Windows — Portable ZIP**](windows/) (2.2.0) | No-install ZIP archive (`SciPlayer-2.2.0-Portable-x64.zip`): extract anywhere and run `SciPlayer.exe` (or `Start SciPlayer.bat` if antivirus software blocks/deletes unsigned `.exe` launchers). |
| [**SciPlayer for MATLAB**](sciplayer.m) (2.2.0) | One file, base MATLAB only, scriptable from your own code. See [README_MATLAB.md](README_MATLAB.md). |

## FAQ

**Is it free?** Yes, for any non-commercial use: research, teaching, study, personal use, and use
by charitable, educational, public research and government organisations. For commercial use,
please get in touch (open an issue).

**macOS or Linux?** The installer is for Windows 11 (64-bit). The MATLAB edition runs wherever
MATLAB does. The Windows app's Python source also runs on Linux with its dependencies installed
(its tests run there); macOS has not been tried yet.

**Does it change my files?** Never. SciPlayer only reads them.

**Is the scrubbing copy used for measurements?** No. Traces, relative change values, ROI means and
exports always come from the exact frames.

## Ideas for what comes next

* A **change trace**: how much each frame differs from the one before, so that peaks point to
  where something happened in a long recording.
* A macOS build.
* Calibrated distances and angles, side-by-side comparison of two recordings.

Tell us what you need in [Issues](https://github.com/HaoChen72/SciPlayer---An-easy-to-use-video-player-for-frame-by-frame-science-exploration/issues).
Bug reports and ideas are very welcome.

## Licence

SciPlayer is free for non-commercial use under the
[PolyForm Noncommercial License 1.0.0](LICENSE.md). Commercial use needs a separate licence from
the author. The Windows installer also contains open-source components (Python, Qt, FFmpeg,
NumPy and others), each under its own licence, listed in [windows/LICENSES.txt](windows/LICENSES.txt).

## Cite

If SciPlayer helps your work, please cite it: GitHub's **Cite this repository** button (from
[CITATION.cff](CITATION.cff)) gives the reference.

## Acknowledgements

SciPlayer stands on excellent open-source work: [Qt / PySide6](https://www.qt.io/qt-for-python),
[pyqtgraph](https://www.pyqtgraph.org/), [FFmpeg](https://ffmpeg.org/) and
[PyAV](https://github.com/PyAV-Org/PyAV), [NumPy](https://numpy.org/), [SciPy](https://scipy.org/),
[tifffile](https://github.com/cgohlke/tifffile), [h5py](https://www.h5py.org/),
[Pillow](https://python-pillow.org/), [python-sounddevice](https://github.com/spatialaudio/python-sounddevice)
and [conda-forge](https://conda-forge.org/).

<p align="center"><br>⭐ <b>If SciPlayer saves you time, a star helps others find it.</b> ⭐</p>
