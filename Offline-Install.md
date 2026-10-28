This is how you can perform an offline install from a cache archive. The cache will not be updated and the cli will not try to contact the internet.

## Prerequisites

- An archive manager that can extract tar archives
    - Linux: Probably any archive manager
    - MacOs: Keka
    - Windows: 7z
- [stalker-gamma-cli](https://github.com/FaithBeam/stalker-gamma-cli/releases) version 1.14.2 or greater (the latest release is recommended)
- A profile created with `stalker-gamma config create` (see the install guide for your OS)

## Instructions

https://gofile.io/d/c3n4UC

The archive is a snapshot of GAMMA from when it was made, so it may be older than the current GAMMA release. Once you're back online, run `stalker-gamma update check` and `update apply` to catch up. You can also [create your own archive](Create-Offline-Install) from an up-to-date install.

1. Download a cache archive from the link above. It is ~45GB.
2. Extract the archive to the cache folder you set with `stalker-gamma config create`
    - You can view your current settings with the `stalker-gamma config info` command
3. Perform a full install with these switches and options. Point them at the `modpack_maker_list.txt` and `modlist.txt` from the archive. In archives made with [Create Offline Install](Create-Offline-Install), they're at the top level.
    ```bash
    stalker-gamma full-install \
    --offline \
    --mod-pack-maker-path $PATH_TO_MODPACKMAKERLIST \
    --mod-list-path $PATH_TO_MODLIST
    ```
4. If done correctly, the output from the full-install command should only show `Extract` progress

![1](https://github.com/user-attachments/assets/453f8823-d901-4c71-af2e-9cb3b7c1df76)
![2](https://github.com/user-attachments/assets/a38be34b-0e8d-4e6a-8030-d607776aeb41)
![3](https://github.com/user-attachments/assets/4c655c72-7579-4006-b685-78c13b759809)
![4](https://github.com/user-attachments/assets/851568eb-2d4a-478e-b6bc-b0bdef67bc74)
![5](https://github.com/user-attachments/assets/22e9dbd0-374f-4880-8562-bb829ac195eb)
