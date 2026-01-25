Perform prerequisites and then choose either Sikarugir or Heroic method.

## Prerequisites

- [Homebrew](https://brew.sh/)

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

## Sikarugir Method

[Video Instructions](https://www.youtube.com/watch?v=Y48kI_tO66w)

After following [Prerequisites](#Prerequisites) section:

1. Install Sikarugir
    ```bash
    brew install --cask Sikarugir-App/sikarugir/sikarugir
    ```
2. Create WINE bottle with Sikarugir creator
3. Configure bottle to use DXVK
4. Configure bottle to run gamma/gamma/ModOrganizer.exe
5. Install winetricks dependencies in bottle
    - d3dcompiler_43
    - d3dcompiler_47
    - d3dx10
    - d3dx11_43
    - d3dx9
    - vcrun2022
6. Run bottle which opens ModOrganizer, select Anomaly DX11.exe
7. Play

