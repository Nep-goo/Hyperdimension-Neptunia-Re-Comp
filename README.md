<p align="center">
    <img src="images/icon.png" width="256"/>
</p>

<h1 align="center">Hyperdimension Neptunia Recompiled</h1>

---

> [!WARNING]
> **This is an experimental release.** It has been tested on very few PCs so far. Expect bugs, back up your saves, and please [report what goes wrong](#how-do-i-report-a-problem).

Hyperdimension Neptunia Recompiled is an unofficial PC port of the PlayStation 3 version of Hyperdimension Neptunia created through the process of static recompilation. The port runs on Windows and adds high resolutions, high frame rates, mouse and keyboard support, a launcher with an installer, and mod support.

**This project does not include any game files. You must provide the files from your own copy of the game to install it.**

[Check out the latest version here](https://github.com/Nep-goo/Hyperdimension-Neptunia-Re-Comp/releases).

The game's PowerPC code is translated to C++ ahead of time and compiled into a normal Windows program. The PlayStation 3's system libraries, graphics chip and co-processors are replaced by native code.

## Table of Contents

- [Minimum System Requirements](#minimum-system-requirements)
- [How to Install](#how-to-install)
- [Features](#features)
- [Known Issues](#known-issues)
- [FAQ](#faq)
- [Credits](#credits)

## Minimum System Requirements

- CPU with support for the AVX2 instruction set:
  - Intel: Haswell (Intel Core 4th Generation)
  - AMD: Ryzen
- GPU with support for Direct3D 11 (Vulkan 1.3 for the Vulkan renderer), with an up-to-date driver
- Memory:
  - 8 GB
- Operating System:
  - Windows 10 or 11, 64-bit
- Storage:
  - About 5 GB

> [!NOTE]
> The slowest PC tried so far has a Ryzen 3 2200G and a Radeon RX 550. It reached 60 FPS in dungeons at the original 720p with Direct3D 12.

## How to Install

1) You need the following:

    - Hyperdimension Neptunia for PlayStation 3, **USA version (BLUS30701)**. Other regions are **not supported**.
    - A decrypted disc image (`.iso`) of it, or a folder with the disc's files (the one that holds `PS3_GAME`).
    - DLC is optional: `.pkg` files of the USA version, one by one, in a folder or in a `.zip`.

2) Download the latest version from the [Releases](https://github.com/Nep-goo/Hyperdimension-Neptunia-Re-Comp/releases) page and unpack the **whole** `.zip` into a normal folder, for example `C:\Games\Neptunia`. Do not use `Program Files`.

3) Open `NeptuniaLauncher.exe` and drop the disc image on the window, together with your DLC if you have some.

4) Press **PLAY**. `F1` opens the options in the game.

> [!NOTE]
> The program is not signed, so Windows may show a "protected your PC" box at the first start. Choose **More info**, then **Run anyway**.

## Features

### Easy to Use Installer

The launcher checks your disc image, installs the game and its DLC, and tells you what is wrong if a file does not fit. Your original files are only read.

### Options Menu

Graphics, sound and controls can be changed in the launcher, and most of them in the game with `F1`.

### High Resolution Enhancements

- Internal resolution of up to four times the original 720p (2880p).
- MSAA up to 8x, with smooth edges for hair and foliage, and FXAA.
- Anisotropic texture filtering up to 16x.
- A longer view distance in dungeons.
- Switches for depth of field and bloom.

### High Frame Rate Support

Dungeons and battles ran at 30 FPS on the PlayStation 3. Here they run at 60 FPS by default, with higher targets for faster monitors. The original 30 FPS can be chosen too.

### Three Renderers

Direct3D 11, Direct3D 12 and Vulkan.

### Mouse and Keyboard

The mouse works in all menus: click button prompts and lists, drag the zoom bar of the dungeon map, choose places on the world map. It can be switched off.

### Controllers

Xbox and PlayStation controllers work, with matching button pictures. The light bar of PlayStation controllers takes the colour of the land you are in.

### Mod Support

Drop a mod on the launcher as a `.zip` or folder. Mods replace files while the game runs, so your installed game stays unchanged. The launcher can also unpack the game's files for people who want to make mods.

### Trophies and Saves

Trophies unlock with a notification and are listed in the options menu. Saves can be imported from RPCS3.

## Known Issues

### Short Stop at the Start of Battles

There is a pause of about 0.1 seconds when a battle starts. It comes from the way the game loads a battle.

### Ultrawide Is Experimental

Wider pictures than 16:9 work, but the dark shade behind menus does not reach the sides of the screen.

### High Frame Rate Glitches

The game was made for 30 FPS. Many problems at higher frame rates are fixed, but some may be left. If something looks wrong, set **Dungeons and battles** to 30 FPS on the launcher's **GAME** page and check whether it is still there. Please mention the result in your report.

### Original Game Bugs

Bugs that also happen on the PlayStation 3 are normally left as they are.

## FAQ

### How do I report a problem?

1) In the launcher, open the page **GAME** and choose **Report a problem**. It makes one `.zip` in the folder `reports`.
2) [Open an issue](https://github.com/Nep-goo/Hyperdimension-Neptunia-Re-Comp/issues/new/choose), attach that file, and write what you were doing, what happened, and whether it happens again.

The file holds logs, crash reports, your settings and the names of your PC's parts. It does not hold saves, game files or your Windows user name.

### Why does the launcher not accept my game?

- Only the USA version (BLUS30701) works.
- The disc image must be decrypted and complete.
- The game's program must be the original, unmodified one.

### Why was some of my DLC skipped?

DLC of other regions and packages that are locked to a PSN account cannot be installed. The launcher lists what it skipped.

### Where are my saves and settings?

In the folder of the port: saves in `userdata`, settings in `neptunia.ini`.

### How do I update without losing my saves?

Close the game and copy the files of the new version over the old ones. Saves, settings, the installed game, DLC and mods stay.

### How can I improve performance?

- **GRAPHICS** page: set Internal resolution to 1x, MSAA to Off and View distance to Original.
- PC with two graphics chips: set Renderer to Direct3D 12 on the **DISPLAY** page.

### What are the keyboard bindings?

Pad|Key
-|-
Cross (A)|Z, Space
Circle (B)|X, Backspace
Square (X)|A
Triangle (Y)|S
L1 / R1|Q / E
L2 / R2|1 / 3
Start|Enter
Select|Right Shift
D-Pad|Arrow Keys
Left Stick|I, J, K, L

They can be changed in the launcher.

### Will other regions, Linux or Steam Deck be supported?

Not at the moment.

### Where can I get the game?

Not here. Please do not ask for game files or share them in the issues.

## Credits

- [RPCS3](https://github.com/RPCS3/rpcs3), for its knowledge of the PlayStation 3's file formats and behaviour
- [SDL](https://github.com/libsdl-org/SDL), [Dear ImGui](https://github.com/ocornut/imgui), [DirectX Shader Compiler](https://github.com/microsoft/DirectXShaderCompiler), [volk](https://github.com/zeux/volk), [Vulkan Memory Allocator](https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator) and the [Vulkan Headers](https://github.com/KhronosGroup/Vulkan-Headers)
- Much of the port's code was written with an AI assistant (Claude).

Hyperdimension Neptunia is the property of Idea Factory and Compile Heart. This project is not affiliated with or endorsed by Idea Factory, Compile Heart, NIS America, SEGA or Sony.
