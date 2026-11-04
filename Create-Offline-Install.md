You can create your own cache backup that can be installed completely offline. See [Offline Install](Offline-Install) for how to install from it with `full-install --offline-archive-path`.

## Prerequisites

- A working `full-install` with its cache (not a `--minimal` install, which deletes the cache)
- tar (built into Linux, macOS and Windows 10+)

## Create Backup

Run this command from the directory that contains your cache directory. It creates an archive with your cache, `modpack_maker_list.txt` and `modlist.txt`.

The command assumes the layout from the install guides (`gamma/cache` and `gamma/gamma`), so run it from inside the outer `gamma` folder. It also assumes the default `G.A.M.M.A` MO2 profile. Adjust the paths if yours differ (`stalker-gamma config info` shows them).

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

Note: there's no point compressing the archive. The gains are minimal.
