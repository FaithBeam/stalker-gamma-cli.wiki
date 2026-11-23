Install the prerequisites and the CLI, install GAMMA, then set up a Sikarugir bottle to run it.

## Prerequisites

- [Homebrew](https://brew.sh/)
  ```bash
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
  ```
- Rosetta 2 (on Apple Silicon Macs)
  ```bash
  softwareupdate --install-rosetta --agree-to-license
  ```

## Install the CLI

```bash
brew tap faithbeam/stalker-gamma
brew install --cask stalker-gamma
```

## Install GAMMA

The paths are relative to the folder you run this in. Use absolute paths if you want GAMMA somewhere else. A full install needs about 150 GB.

```bash
stalker-gamma config create \
--anomaly gamma/anomaly \
--gamma gamma/gamma \
--cache gamma/cache \
--download-threads 4

stalker-gamma full-install
```

If the install fails partway, rerun it with `--resume`. See [Troubleshooting](Troubleshooting).

## Sikarugir Method

[Video Instructions](https://www.youtube.com/watch?v=Y48kI_tO66w)

After completing the steps above:

1. Install [Sikarugir](https://github.com/Sikarugir-App/Sikarugir)
   ```bash
   brew install --cask Sikarugir-App/sikarugir/sikarugir
   ```
2. Create a WINE bottle with the Sikarugir creator
   - Download and choose `WS12WineCX24.0.7_7`
3. Configure the bottle to use D3DMetal or DXVK
4. Configure the bottle to run `gamma/gamma/ModOrganizer.exe`
5. Install these winetricks dependencies in the bottle
   - corefonts
   - d3dcompiler_43
   - d3dcompiler_47
   - d3dx10
   - d3dx11_43
   - d3dx9
   - vcrun2022
6. Run the bottle, which opens ModOrganizer
7. Play

## Better Performance

The [FSR 1 addon](FSR-Upscaling) works with D3DMetal. Play at a lower resolution and let FSR upscale it to your display.

### Frame Generation

[lsfg-metal](https://github.com/FaithBeam/lsfg-metal) brings Lossless Scaling frame generation to macOS. It works with D3DMetal, DXMT and DXVK in a Sikarugir bottle, and GAMMA has been tested with it at 60 → 120 fps (2x) at 1080p.

You need your own copy of [Lossless Scaling](https://store.steampowered.com/app/993090/Lossless_Scaling/) from Steam, because lsfg-metal uses its `Lossless.dll`.

```bash
brew install FaithBeam/lsfg-metal/lsfg-metal
lsfg-metal-cli find-dll
lsfg-metal-sikarugir -m 2 ~/Applications/Sikarugir/GAMMA.app
```

Replace `GAMMA.app` with the name of your bottle. `-m 2` doubles your frame rate and ignores the config file. Frame generation adds some input latency.

Limit the frame rate in GAMMA's settings to your target frame rate divided by the multiplier. For example, to reach 120 fps with `-m 2`, limit GAMMA to 60 fps.

| Target | `-m 2` | `-m 3` | `-m 4` |
| --- | --- | --- | --- |
| 120 fps | 60 fps | 40 fps | 30 fps |

See the [lsfg-metal README](https://github.com/FaithBeam/lsfg-metal#readme) for configuration and troubleshooting.

## Updating

```bash
brew upgrade --cask stalker-gamma
stalker-gamma update check
stalker-gamma update apply --preserve-user-settings --preserve-mcm-settings
```

See [Advanced](Advanced) for what these switches do.

## Missing Red Dot Sights / Misc Broken Shaders

If your red dot sights are missing while using D3DMetal, add this mod to the end of your ModOrganizer mod list to restore them:

[D3DMetal DXMT Reflex Reticle Fix v2.7z](https://files.faith-beam.com/mods/D3DMetal%20DXMT%20Reflex%20Reticle%20Fix%20v2.7z)

## Note

- CrossOver and Heroic methods were listed previously, but new versions of CrossOver don't work with [multithreaded exes](https://github.com/themrdemonized/xray-monolith)
  - CrossOver 24 is the last version that works, but CX 24 doesn't have GPTK3
  - I don't feel like maintaining the Heroic method, so off it goes
