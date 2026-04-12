Perform prerequisites and then choose Crossover, Sikarugir or Heroic method.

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

## Crossover Method

### Prerequisites

- [Crossover](https://www.codeweavers.com/crossover)
- winetricks
    ```bash
    brew install winetricks
    ```

### Scripted Install

1. Terminal: Run command:

    ```bash
    BOTTLENAME="Stalker GAMMA" && \
    CXAPPPATH="/Applications/CrossOver.app" && \
    BOTTLEPATH="$HOME/Library/Application Support/CrossOver/Bottles/$BOTTLENAME" && \
    CXBOTTLECONFPATH="$BOTTLEPATH/cxbottle.conf" && \
    CXCROSSOVERPATH="$CXAPPPATH/Contents/SharedSupport/CrossOver" && \
    CXWINESERVERPATH="$CXCROSSOVERPATH/bin/wineserver" && \
    CXWINEPATH="$CXCROSSOVERPATH/lib/wine/x86_64-unix/wine" && \
    "$CXCROSSOVERPATH/bin/cxbottle" --create --bottle "$BOTTLENAME" --template win10_64 && \
    echo '"WINEMSYNC" = "1"' >> "$CXBOTTLECONFPATH" && \
    echo '"CX_GRAPHICS_BACKEND" = "d3dmetal"' >> "$CXBOTTLECONFPATH" && \
    WINEPREFIX="$BOTTLEPATH" WINESERVER="$CXWINESERVERPATH" WINE="$CXWINEPATH" winetricks --unattended --force --optout d3dcompiler_43 d3dcompiler_47 d3dx10 d3dx11_43 d3dx9 vcrun2022 && \
    open "$CXAPPPATH"
    ```
    - Replace BOTTLENAME and CXAPPPATH as necessary
2. Crossover: Add ModOrganizer shortcut to Stalker Gamma bottle
    1) Run Command > Browse > gamma/gamma/ModOrganizer.exe > Save Command As Launcher

This script:

1. Creates the Crossover bottle "Stalker GAMMA"
2. Sets D3DMetal as the graphics backend and enables MSync
3. Installs `d3dcompiler_43 d3dcompiler_47 d3dx10 d3dx11_43 d3dx9 vcrun2022` dependencies into the bottle via winetricks
4. Opens Crossover

### Manual Install

1. Crossover: Create Stalker Gamma bottle
    - Bottle > New Bottle (⌘N)
2. Terminal: Install winetricks dependencies into Stalker Gamma bottle
    1) ```bash
       WINEPREFIX=PATH_TO_YOUR_BOTTLE winetricks --unattended --force d3dcompiler_43 d3dcompiler_47 d3dx10 d3dx11_43 d3dx9 vcrun2022
       ```
3. Crossover: Add ModOrganizer shortcut to Stalker Gamma bottle
    1) Run Command > Browse > gamma/gamma/ModOrganizer.exe > Save Command As Launcher
4. Crossover: Set D3DMetal or DXVK as Graphics backend
5. Crossover: Run ModOrganizer

#### How to get bottle path

1) Crossover: Bottle Actions > "Open C: Drive"
2) Finder: View > Show Path Bar (⌥⌘P)
3) Finder: Right click the parent folder of 'drive_c' > Copy "Stalker Gamma" as Pathname

Bottle path looks like this:

`'/Users/tech/Library/Application Support/CrossOver/Bottles/Stalker GAMMA'`

## Sikarugir Method

[Video Instructions](https://www.youtube.com/watch?v=Y48kI_tO66w)

After following [Prerequisites](#Prerequisites) section:

1. Install Sikarugir
    ```bash
    brew install --cask Sikarugir-App/sikarugir/sikarugir
    ```
2. Create WINE bottle with Sikarugir creator
3. Configure bottle to use D3DMetal or DXVK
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

## Heroic Games Launcher Method

### Prerequisites

- Install Rosetta2
    ```
    softwareupdate --install-rosetta --agree-to-license
    ```
- Install winetricks and zenity:
    ```
    brew install winetricks zenity
    ```

1. Install [Heroic Games Launcher](https://heroicgameslauncher.com)
2. Open Heroic
3. Install Wine-Crossover-latest
    - Wine Manager > Wine-Crossover > Wine-Crossover-latest
4. Create Stalker GAMMA game
    - Library > ADD GAME
        - Title: Stalker GAMMA
        - Show Wine Settings > Wine Version: Wine Crossover
        - Select Executable: gamma/ModOrganizer.exe
    - Finish
5. Enable DXVK
    - Stalker GAMMA Settings > Check Auto Install/Update DXVK on Prefix
6. Install Winetricks dependencies:
    - Stalker GAMMA Settings > Winetricks:
        - d3dcompiler_43
        - d3dcompiler_47
        - d3dx10
        - d3dx11_43
        - d3dx9
        - vcrun2022
7. Run game > ModOrganizer opens
8. Select Anomaly DX11.exe
9. Play