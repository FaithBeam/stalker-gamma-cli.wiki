This is how you can perform an offline install from a cache archive. The cache will not be updated and the cli will not try to contact the internet.

https://gofile.io/d/c3n4UC

## Prerequisites

- An archive manager that can extract tar file compressed with zstd (.tar.zst)
    - Linux: Probably any archive manager
    - MacOs: Keka
    - Windows: 7z 26.00 or newer (need to extract twice though)
- [stalker-gamma-cli](https://github.com/FaithBeam/stalker-gamma-cli/releases) version 1.14.2 or greater

## Instructions

1. Download a cache archive from the link above. It is ~45GB.
2. Download modpack_maker_list.txt
3. Download modlist.txt
4. Extract archive to where you defined the cache from the `stalker-gamma config create` command
    - You can view your current settings with `stalker-gamma config info` command
5. Perform a full install with proper switches and options
    ```
    stalker-gamma full-install \
    --offline \
    --mod-pack-maker-path $PATH_TO_MODPACKMAKERLIST \
    --mod-list-path $PATH_TO_MODLIST
    ```
6. If done correctly, the output from the full-install command should only show `Extract` progress

![1](https://github.com/user-attachments/assets/453f8823-d901-4c71-af2e-9cb3b7c1df76)
![2](https://github.com/user-attachments/assets/a38be34b-0e8d-4e6a-8030-d607776aeb41)
![3](https://github.com/user-attachments/assets/4c655c72-7579-4006-b685-78c13b759809)
![4](https://github.com/user-attachments/assets/851568eb-2d4a-478e-b6bc-b0bdef67bc74)
![5](https://github.com/user-attachments/assets/22e9dbd0-374f-4880-8562-bb829ac195eb)
