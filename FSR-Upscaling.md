[Anomaly FSR 1](https://github.com/FaithBeam/stalker-anomaly-fsr) is an optional addon that upscales the game with AMD FidelityFX Super Resolution 1.0. Play at a lower resolution for more FPS, and FSR upscales it to your monitor's resolution. It looks sharper than the plain bilinear stretch Windows or your monitor would do.

It isn't part of GAMMA, and the CLI doesn't install it. You add it to Mod Organizer yourself.

## Requirements

- The **DX11** renderer (`AnomalyDX11.exe` / `AnomalyDX11AVX.exe`)
- Modded exes. GAMMA already includes them.
- Windows 10 or 11, Linux with Proton, or macOS with D3DMetal (Sikarugir / CrossOver / Whisky)
- Optional: MCM for in-game settings (included in GAMMA)

## Install

1. Download `Anomaly-FSR1-<version>.zip` from the [Releases](https://github.com/FaithBeam/stalker-anomaly-fsr/releases) page
2. In Mod Organizer, click **Install a new mod from an archive** and select the zip
3. Enable the mod. Load order doesn't matter.
4. In game, go to **Options > Video**, choose **Borderless** or **Fullscreen** and a resolution lower than your monitor's
5. Load a save. The screen blinks once, and FSR is active from then on

## Picking a Resolution

AMD's FSR 1 quality modes, as a fraction of your display resolution:

| Mode | Scale | 1920×1080 | 2560×1440 | 3840×2160 |
| --- | --- | --- | --- | --- |
| Ultra Quality | 77% | 1477×831 | 1970×1108 | 2954×1662 |
| Quality | 67% | 1280×720 | 1706×960 | 2560×1440 |
| Balanced | 59% | 1129×635 | 1506×847 | 2259×1270 |
| Performance | 50% | 960×540 | 1280×720 | 1920×1080 |

You can only pick resolutions in the game's list, so choose the closest one.

## Settings

With MCM: **Mod Configuration Menu > FSR 1 Upscaling**. There you can turn FSR on or off, toggle RCAS sharpening and adjust sharpness.

## Limitations

- The first main menu after launching the game isn't upscaled. FSR starts once a save loads.
- DX8, DX9 and DX10 renderers aren't supported, so it doesn't work with the [Steam Deck / Potato Mode](FPS-Config-|-Steam-Deck-|-Potato-Mode-Modlist) DX8/DX9 setups.
- ReShade is untested with it.

See the [addon's README](https://github.com/FaithBeam/stalker-anomaly-fsr#readme) for the full details, how to check that it's working, and how to build it.
