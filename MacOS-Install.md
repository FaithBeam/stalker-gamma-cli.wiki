[Video Instructions](https://www.youtube.com/watch?v=Y48kI_tO66w)

## Prerequisites

- [Homebrew](https://brew.sh/)

## Sikarugir

1. Install stalker-gamma-cli
    ```bash
    brew tap faithbeam/stalker-gamma
    brew install --cask stalker-gamma
    ```
2. Install Stalker GAMMA
    ```bash
    stalker-gamma config create \
    --anomaly gamma/anomaly \
    --gamma gamma/gamma \
    --cache gamma/cache \
    --download-threads 4

    stalker-gamma full-install
    ```
3. Install Sikarugir
    ```bash
    brew install --cask Sikarugir-App/sikarugir/sikarugir
    ```
4. Create WINE bottle with Sikarugir creator
5. Configure bottle to use DXVK
6. Configure bottle to run gamma/gamma/ModOrganizer.exe
7. Install winetricks dependencies in bottle
    - d3dcompiler_43
    - d3dcompiler_47
    - d3dx10
    - d3dx11_43
    - d3dx9
    - vcrun2022
8. Run bottle which opens ModOrganizer, select Anomaly DX11.exe
9. Play

