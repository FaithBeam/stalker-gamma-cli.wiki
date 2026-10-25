Perform prerequisites and then choose Sikarugir method.

## Prerequisites

- [Homebrew](https://brew.sh/)
  ```bash
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
  ```
- Rosetta2 (if using M Series mac)
  ```bash
  softwareupdate --install-rosetta --agree-to-license
  ```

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

1. Install [Sikarugir](https://github.com/Sikarugir-App/Sikarugir)
   ```bash
   brew install --cask Sikarugir-App/sikarugir/sikarugir
   ```
2. Create WINE bottle with Sikarugir creator
   - Download and choose `WS12WineCX24.0.7_7`
3. Configure bottle to use D3DMetal or DXVK
4. Configure bottle to run gamma/gamma/ModOrganizer.exe
5. Install winetricks dependencies in bottle
   - corefonts
   - d3dcompiler_43
   - d3dcompiler_47
   - d3dx10
   - d3dx11_43
   - d3dx9
   - vcrun2022
6. Run bottle which opens ModOrganizer
7. Play

## Note

- Crossover and Heroic methods were listed previously but new versions of Crossover do not work with [Multithreaded exes](https://github.com/themrdemonized/xray-monolith)
  - Crossover 24 is the last version that works, but CX 24 doesn't have GPTK3
  - I don't feel like maintaining the Heroic method so off it goes

## Missing Red Dot Sights / Misc broken shaders

If your red dot sights are missing while using D3DMetal, add corresponding mod to the end of ModOrganizer which should restore your red dot sights.

[D3DMetal DXMT Reflex Reticle Fix v2.7z](https://raw.githubusercontent.com/wiki/FaithBeam/https://github.com/FaithBeam/stalker-gamma-cli.wiki/resources/D3DMetal DXMT Reflex Reticle Fix v2.7z)
