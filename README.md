# Diablo 2 LoD Glide/DDraw to OpenGL Wrapper (D2GL)
[![Github All Releases](https://img.shields.io/github/downloads/bayaraa/d2gl/total.svg)](https://github.com/bayaraa/d2gl/releases) [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://github.com/bayaraa/d2gl/blob/master/LICENSE.md)

D2GL is a Diablo 2 LoD Glide/DDraw to OpenGL wrapper that translates glide/ddraw calls to OpenGL calls. This makes D2 run better on modern hardware/OS and easier to switch between fullscreen and windowed modes, and resolves certain window and cursor-related issues. Additionally, it includes several libretro shaders for upscaling to higher resolutions, and allows for in-game text to be displayed in high-definition, D2DX's motion prediction, other QOL features.

### 🚩 Bug/Crash Report (***Important!***)

Please don't just say it crashes. I can't do anything without additional information!  
If you want to report bug or crash please include details about your system (OS, hardware), what you doing when crash occured, are other mods included (like plugy, basemod etc), is crashing on both wrappers (glide, ddraw).  
Also run game.exe with `-3dfx -log` it will create `d2gl.log` and attach this along with diablo2's log file like this `D2230410.txt`. It helps investigation.

## MXL 1.0.7

Based on [GavinK88/d2gl-mxl-1.0](https://github.com/GavinK88/d2gl-mxl-1.0) 1.0.5, with:

- [adam-poulton/d2gl](https://github.com/adam-poulton/d2gl) 1.3.3.4 merged in. Panels and filled rectangles now hide HD text drawn before them, so:
  - item names (Alt) no longer show over the inventory and other panels;
  - text no longer shows through Median XL's settings windows;
  - the switches, dropdown arrows and OK button of the loot filter rule editor are visible again (they were drawn under the editor's background);
  - the skill tooltip is drawn over the control panel.
  
  The same merge also brings a borderless window mode, the cursor staying locked in the window, and no stray click when the window loses focus.
- [metalgrid/d2gl-mxl-1.0](https://github.com/metalgrid/d2gl-mxl-1.0): item names (Alt) follow motion prediction with HD text on.
- The FPS counter is drawn after the whole UI. In MXL it sits on the control panel, which now hides HD text drawn before it.

- 1.0.7: the same fixes work with DDraw. There the black backgrounds d2gl used to draw again over the game (the loot filter rule editor's among them) are left to the game, which draws them in order, and they hide the HD text under them.

The fixes work with both renderers, Glide (`-3dfx`, the MXL launcher's default) and DDraw. With DDraw these backgrounds keep the game's own look instead of d2gl's.
Built with Visual Studio 2022 Build Tools: `msbuild d2gl.sln /p:Configuration=Release /p:Platform=x86`, output in `bin\Release`.

## Features

- In-Game Option Menu(`Ctrl+O`) to change settings on fly.
- Upscale to higher resolution using RetroArch's slang shaders.
- Switch some parts in game to high-definition (all text, cursor etc.).
- Unlocked FPS (menu screen 45fps / ingame unlocked).
- Modified version of "D2DX's Unit/Weather Motion Predictor" feature (better with v-sync on).
- Few graphic post processing effects (Lut, sharpen, FXAA etc.).
- Fast switching windowed to fullscreen with `Alt+Enter` key.

## Requirements

- Diablo 2 LoD: ``1.09d``, ``1.10f``, ``1.11``, ``1.11b``, ``1.12a``, ``1.13c``, ``1.13d``, ``1.14d``.
- Windows 7/8/10/11, Linux with Wine (Proton, Lutris etc), MacOS with Wine (Crossover).
- GPU with minimum OpenGL 3.3 support.

## Installation

### Installation on the new MXL Launcher
- Open the launcher and click the settings icon (gear icon, next to the big red button)
- Hover over the warning symbol next to "Unofficial Graphics Drivers", read and acknowledge this notice.
- Check/Enable Glide3x.dll if you wish to use Glide as your rendering backend or Ddraw.dll for DDraw
- Close the launcher
- Download from [Releases](https://github.com/GavinK88/d2gl-mxl-1.0/releases)
- Extract the files from the Release.zip into the folder MXL is using (this is C:\Games\median-xl by default if you did not specify during installation)
- Open the launcher and launch your game if everything is up to date.

See [Installation](https://github.com/bayaraa/d2gl/wiki/Installation) for instructions .

## Configuration

See [Configuration](https://github.com/bayaraa/d2gl/wiki/Configuration).

## Compatibility

See [Compatibility](https://github.com/bayaraa/d2gl/wiki/Compatibility).

## Development

Development was tested on: VS 2022 17.0.4 (failed to compile due to linker errors), VS 2022 17.7.4 (failed to compile). VS 2022 17.9.7 (success)

## Credits

Diablo II modding community (The Phrozen Keep) and **Everyone** who makes d2 mod and their source codes available.

- SGD2FreeRes D2 Custom Resolution (Mir Drualga).
- D2DX's Unit/Weather Motion Predictor (Bolrog).
- Libretro's slang shaders (RetroArch).
- The OpenGL Extension Wrangler Library (Brian Paul).
- OpenGL Mathematics (GLM) (G-Truc Creation).
- FXAA implementation by Timothy Lottes (NVIDIA).
- Dear ImGui (Omar Cornut).
- stb_image, stb_image_write (Sean Barrett).
- MurmurHash3 (Austin Appleby).
- MSDF Atlas Generator (Chlumsky).
- Shader Minifier (laurentlb).
- SPIRV-Cross, glslang (KhronosGroup).
- Detours (Microsoft).
- MXL pre-1.0 D2GL changes (Pooquer)

## Some Screenshots

![Screenshot010](https://user-images.githubusercontent.com/2043880/220664490-2a9b34d8-ca7c-4e52-a57d-d43c508f5813.png)
![Screenshot012](https://user-images.githubusercontent.com/2043880/220668775-3351be3b-27fa-4800-883f-09e5eb935c47.png)
![Screenshot013](https://user-images.githubusercontent.com/2043880/220666692-967a8c13-f480-4ac6-af1e-b45fda3bdee3.png)
![Screenshot002](https://user-images.githubusercontent.com/2043880/220667272-a83aa2cd-d038-41ea-a878-a6e148b8f9f6.png)
