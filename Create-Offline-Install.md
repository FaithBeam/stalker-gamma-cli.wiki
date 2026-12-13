You can create your own cache backup that can be installed completely offline. See [Offline Install](Offline-Install) for how to install from it with `full-install --offline-archive-path`.

## Prerequisites

- [stalker-gamma-cli](https://github.com/FaithBeam/stalker-gamma-cli/releases) version 1.51.0 or greater (the latest release is recommended)
    - On older versions, use the [manual steps](#manual-backup-older-versions) instead
- A working `full-install` with its cache (not a `--minimal` install, which deletes the cache)
- Free space for the backup, about the size of your cache folder

## Create Backup

```bash
stalker-gamma cache backup
```

This creates a tar archive with your cache folder and your MO2 profile's `modpack_maker_list.txt` and `modlist.txt`. The paths come from your active profile, so you can run it from any folder (`stalker-gamma config info` shows them). The MO2 profile is `mo2Profile` in your profile, `G.A.M.M.A` by default.

The backup is written to the current folder and named after the GAMMA version it contains, for example `stalker-gamma-0.9.5-cache.2026-12-09.tar`. If the version can't be found, it's named `stalker-gamma-cache.<date>.tar`.

To write it somewhere else, pass a folder or a file path with `--output`:

```bash
stalker-gamma cache backup --output /path/to/backups/
```

When it finishes, it prints the `full-install --offline-archive-path` command that installs the backup.

| Option | Description |
| --- | --- |
| `--output <path>` | Folder to write the backup to, or the backup's file path. Defaults to the current folder. |
| `--verbose` | More detailed logging. |
| `--json` | NDJSON output. See [JSON Output](Json-Output). |

The backup stops before writing anything if:

- the cache can't be installed offline (for example after a `--minimal` install)
- `modpack_maker_list.txt` or `modlist.txt` is missing from your MO2 profile
- a file with the backup's name already exists
- there isn't enough free space

While it's being written, the file ends in `.partial`. It's renamed when the backup finishes, and deleted if the backup fails or you stop it.

Note: the backup isn't compressed. Compressing it saves very little.

## Manual backup (older versions)

On versions older than 1.51.0, create the archive with tar (built into Linux, macOS and Windows 10+). Run these commands from the directory that contains your cache directory. They create an archive with your cache, `modpack_maker_list.txt` and `modlist.txt`.

The commands assume the layout from the install guides (`gamma/cache` and `gamma/gamma`), so run them from inside the outer `gamma` folder. They also assume the default `G.A.M.M.A` MO2 profile. Adjust the paths if yours differ (`stalker-gamma config info` shows them).

**Linux / macOS (bash, zsh):**

```bash
tar -cvf "stalker-gamma-cache.$(date +%F).tar" ./cache/ -C ./gamma/profiles/G.A.M.M.A modlist.txt modpack_maker_list.txt
```

**fish:**

```fish
tar -cvf stalker-gamma-cache.(date +%F).tar ./cache/ -C ./gamma/profiles/G.A.M.M.A modlist.txt modpack_maker_list.txt
```

**Windows (PowerShell):**

```powershell
tar -cvf "stalker-gamma-cache.$(Get-Date -Format yyyy-MM-dd).tar" ./cache/ -C ./gamma/profiles/G.A.M.M.A modlist.txt modpack_maker_list.txt
```
