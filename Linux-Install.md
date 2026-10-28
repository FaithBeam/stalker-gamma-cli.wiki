## Prerequisites

- unzip
- fuse2

Refer to your package manager for how to install these. unzip is very likely already installed; fuse2 may not be.

## Install the CLI

### AUR (Arch Linux)

You can install [stalker-gamma-cli](https://aur.archlinux.org/packages/stalker-gamma-cli-bin) from the AUR. This puts `stalker-gamma` on your PATH:

```bash
yay -S stalker-gamma-cli-bin
```

### AppImage (any distro)

1. Download either the x64 or arm64 `.AppImage` from the [Releases](https://github.com/FaithBeam/stalker-gamma-cli/releases) page
2. Open a terminal in the folder where the `.AppImage` was downloaded
3. Make the AppImage executable
    ```bash
    chmod +x ./stalker-gamma+linux.x64.AppImage
    ```

In the steps below, replace `stalker-gamma` with `./stalker-gamma+linux.x64.AppImage` if you're using the AppImage.

## Install GAMMA

1. Create a config. The paths are relative to the folder you run this in. Use absolute paths if you want GAMMA somewhere else.
    ```bash
    stalker-gamma config create \
    --anomaly gamma/anomaly \
    --gamma gamma/gamma \
    --cache gamma/cache
    ```
2. Full install. This needs about 150 GB.
    ```bash
    stalker-gamma full-install
    ```
3. Run `gamma/gamma/ModOrganizer.exe` with Wine/Proton, using the [WINEPREFIX](#wineprefix) settings below

If the install fails partway, rerun it with `--resume`. See [Troubleshooting](Troubleshooting).

## WINEPREFIX

- Runner: proton-ge-9-20
- Winetricks/Protontricks
    - d3dcompiler_43
    - d3dcompiler_47
    - d3dx10
    - d3dx11_43
    - d3dx9
    - vcrun2022

## Better Performance

The [FSR 1 addon](FSR-Upscaling) works under Proton. Play at a lower resolution and let FSR upscale it to your display.

## Updating

```bash
stalker-gamma update check
stalker-gamma update apply --preserve-user-settings --preserve-mcm-settings
```

See [Advanced](Advanced) for what these switches do.
