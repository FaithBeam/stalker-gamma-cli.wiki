## Manual

1. Download your operating system's archive from the [Releases](https://github.com/FaithBeam/stalker-gamma-cli/releases) page
2. Extract archive
3. Open a PowerShell terminal in the extracted folder
4. Create a config
    ```powershell
   .\stalker-gamma.exe config create `
   --anomaly gamma/anomaly `
   --gamma gamma/gamma `
   --cache gamma/cache `
   --download-threads 2
    ```
5. Full Install
    ```powershell
    .\stalker-gamma.exe full-install --add-folders-to-win-defender-exclusion --enable-long-paths
    ```
6. Run gamma/ModOrganizer.exe

## Chocolatey (Preferred)

Note: Published Chocolatey versions may be slightly out of date

You can use [chocolatey](https://chocolatey.org) to install stalker-gamma:

```powershell
choco install stalker-gamma
stalker-gamma config create `
   --anomaly gamma/anomaly `
   --gamma gamma/gamma `
   --cache gamma/cache `
   --download-threads 2
stalker-gamma full-install --add-folders-to-win-defender-exclusion --enable-long-paths
```