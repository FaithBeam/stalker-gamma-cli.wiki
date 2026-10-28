## Install the CLI

### Chocolatey (Preferred)

Note: published Chocolatey versions may be slightly out of date.

You can use [chocolatey](https://chocolatey.org) to install stalker-gamma:

```powershell
choco install stalker-gamma
```

### Manual

1. Download the Windows archive from the [Releases](https://github.com/FaithBeam/stalker-gamma-cli/releases) page
2. Extract the archive
3. Open a PowerShell terminal in the extracted folder

In the steps below, replace `stalker-gamma` with `.\stalker-gamma.exe` if you installed manually.

## Install GAMMA

1. Create a config. The paths are relative to the folder you run this in. Use absolute paths (e.g. `C:\Games\gamma\anomaly`) if you want GAMMA somewhere else.
    ```powershell
    stalker-gamma config create `
       --anomaly gamma/anomaly `
       --gamma gamma/gamma `
       --cache gamma/cache `
       --download-threads 2
    ```
2. Full install. This needs about 150 GB.
    ```powershell
    stalker-gamma full-install --add-folders-to-win-defender-exclusion --enable-long-paths
    ```
3. Run `gamma\gamma\ModOrganizer.exe`

If the install fails partway, rerun it with `--resume`. See [Troubleshooting](Troubleshooting).

## Updating

```powershell
stalker-gamma update check
stalker-gamma update apply --preserve-user-settings --preserve-mcm-settings
```

See [Advanced](Advanced) for what these switches do.
