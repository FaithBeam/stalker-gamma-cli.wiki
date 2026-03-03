## Manual

1. Download either x64 or arm64 .AppImage from the [Releases](https://github.com/FaithBeam/stalker-gamma-cli/releases) page
2. Open a terminal in the folder where your .AppImage is downloaded
3. Make AppImage executable
    ```bash
    chmod +x ./stalker-gamma+linux.x64.AppImage
    ```
4. Create a config
    ```bash
   ./stalker-gamma+linux.x64.AppImage config create \
   --anomaly gamma/anomaly \
   --gamma gamma/gamma \
   --cache gamma/cache \
   --download-threads 2
    ```
5. Full Install
    ```bash
    ./stalker-gamma+linux.x64.AppImage full-install
    ```
6. Run gamma/ModOrganizer.exe

## WINEPREFIX

- Runner: proton-ge-9-20
- Winetricks/Protontricks
    - d3dcompiler_43
    - d3dcompiler_47
    - d3dx10
    - d3dx11_43
    - d3dx9
    - vcrun2022
    
## Arch Linux AUR

[stalker-gamma-cli-bin](https://aur.archlinux.org/packages/stalker-gamma-cli-bin)

```bash
yay -S stalker-gamma-cli-bin
```

**Note**

This AUR package is not maintained by me. I may or may not be able to help with broken installs using this method.
