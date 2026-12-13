## Reporting a Bug

Include your logs. This opens the logs folder:

```bash
stalker-gamma debug logs
```

Logs are kept in `stalker-gamma/logs` inside the CLI's app data folder (`%APPDATA%` on Windows, `~/.config` on Linux and macOS).

Also include the command you ran and the output of `stalker-gamma --version`.

## The Install Failed or Stopped Partway

Run the same command again with `--resume`. Addons that already finished are skipped.

```bash
stalker-gamma full-install --resume
stalker-gamma update apply --resume
```

See [Advanced](Advanced#resume-a-failed-install).

## Install failed! Error expanding from <GIT_REPO_NAME> Repo

Example exception:

```
Install failed! Error expanding from <GIT_REPO_NAME>
Url: https://github.com/Grokitach/gamma_setup
Branch: main
Download Path: /home/YOURUSERNAME/gamma/cache/<GIT_REPO_NAME>.git
Destination Dir: /home/YOURUSERNAME/gamma/gamma/mods
Exception Message: incorrect data check
```

Solution:

1) Delete `/home/YOURUSERNAME/gamma/cache/<GIT_REPO_NAME>.git`
2) Run `full-install`

## GitHub Repo Downloads Are Slow

If cloning the GAMMA git repos from GitHub is slow, download them as tar files instead:

- [Stalker_GAMMA.git.tar](https://files.faith-beam.com/gitrepos/Stalker_GAMMA.git.tar)
- [gamma_large_files_v2.git.tar](https://files.faith-beam.com/gitrepos/gamma_large_files_v2.git.tar)
- [gamma_setup.git.tar](https://files.faith-beam.com/gitrepos/gamma_setup.git.tar)
- [teivaz_anomaly_gunslinger.git.tar](https://files.faith-beam.com/gitrepos/teivaz_anomaly_gunslinger.git.tar)

Each tar contains a single `<GIT_REPO_NAME>.git` folder. If a partial copy of that folder is already in your cache, delete it first. Then extract every tar into your cache folder (`stalker-gamma config info` shows where it is):

```bash
tar -xf Stalker_GAMMA.git.tar -C /path/to/gamma/cache
tar -xf gamma_large_files_v2.git.tar -C /path/to/gamma/cache
tar -xf gamma_setup.git.tar -C /path/to/gamma/cache
tar -xf teivaz_anomaly_gunslinger.git.tar -C /path/to/gamma/cache
```

Your cache should now contain `Stalker_GAMMA.git`, `gamma_large_files_v2.git`, `gamma_setup.git` and `teivaz_anomaly_gunslinger.git`. Then run:

```bash
stalker-gamma full-install
```

## ModDB Downloads Fail (Cloudflare)

If an install fails with `Cloudflare challenge detected when retrieving: <url>`, see [Cloudflare: Choose an Option](Cloudflare-Options). It compares the three ways around it: giving the CLI your browser's cookie ([Cloudflare Turnstile](Cloudflare-Turnstile)), the experimental [Stalker GAMMA Server](Stalker-GAMMA-Server), and an [Offline Install](Offline-Install).

## `ModDb temporarily blocked you. Try again in 1 hour.`

ModDB rate-limited your IP. Wait an hour, then rerun with `--resume`. Lowering [Download Threads](Advanced#download-threads) may help.

## Corrupt or Missing Anomaly Files

Check every Anomaly file against its checksum:

```bash
stalker-gamma anomaly check
```

If files are reported as `Corrupt` or `NotFound`, run `stalker-gamma anomaly install` (or `full-install`) again.

## Visual Glitches After Changing Graphics Settings

Clear the shader cache:

```bash
stalker-gamma anomaly purge-shader-cache
```

If you installed ReShade and want it gone:

```bash
stalker-gamma anomaly delete-reshade
```

## Missing Red Dot Sights (macOS / D3DMetal)

See [MacOS Install](MacOS-Install#missing-red-dot-sights--misc-broken-shaders).

## GOG Install: Mod Organizer Has Bad Paths

GOG installs can create a `ModOrganizer.ini` with wrong paths. Fix it with:

```bash
stalker-gamma gog fix-install
```

## Running Out of Disk Space

- `stalker-gamma cache prune check` / `cache prune apply` removes outdated addon archives. See [Advanced](Advanced#freeing-up-cache-space).
- `--minimal` installs use about 100 GB instead of 150 GB. See [Advanced](Advanced#minimal-install).

## Windows: Path Too Long or Files Blocked by Defender

Run `full-install` with:

```powershell
stalker-gamma full-install --enable-long-paths --add-folders-to-win-defender-exclusion
```

## Files Ended Up in the Wrong Place

Relative paths in `config create` are resolved against the folder you ran it from. Check where your profile points:

```bash
stalker-gamma config info
```

Fix a path with `stalker-gamma config set Gamma /absolute/path/to/gamma` (or `Anomaly`, `Cache`).
