---
title: "Performance Tuning"
description: "Helpful suggestions and tuning tips for improving the performance of Star Citizen on Linux"
nav_order: 6
md_message: "You are viewing raw source files... Go to https://wiki.starcitizen-lug.org/ to use the wiki!"
---
# Performance Tuning

## LUG Helper
The [LUG Helper](/Tips-and-Tricks#how-to-run-the-lug-helper)'s Preflight Check will do a quick check of your system for some common issues. Be sure it passes all checks.


## Game Settings

See [CIG's Spectrum post](https://robertsspaceindustries.com/spectrum/community/SC/forum/50259/thread/star-citizen-graphics-settings/) for an explanation of each graphics setting along with what it affects in terms of performance, visuals, or hardware usage. Note: The post is long and continues into the comments.


## Zram & Swap

Zram stores swap in RAM using on-the-fly compression which improves game performance when memory utilization gets high. Some Penguins have had success with zswap instead, but it is less straightforward to optimize properly, so we only include zram instructions here.

We recommend configuring zram AND a swapfile as described below to avoid out of memory crashes and performance issues while playing Star Citizen. _Increase your swap file size further if you intend to run any background applications while playing the game._ See the links in the tip field and example `zram-generator.conf` below for details.  

- For 16GB RAM, we recommend configuring `zram-size = ram` and also at least 24-34GB in a swap file.
- For 32GB RAM, we recommend configuring `zram-size = ram` and also at least 8-18GB in a swap file.
- For 64GB RAM, we recommend configuring `zram-size = ram / 4`. Consider also setting any size swap file as a backup.

When zram-size is set to `ram`, zram-generator will look up the physical ram size and use that number automatically.

{: .important }
> - When using zram, zswap needs to be [disabled](https://wiki.archlinux.org/title/Zswap#Toggling_zswap) to take full advantage of zram.
> - System swap configuration needs to be optimized to take full advantage of zram. Follow the [configuration example here](https://wiki.archlinux.org/title/Zram#Optimizing_swap_on_zram).

{: .tip }
> - See the Arch Wiki for [zram setup](https://wiki.archlinux.org/title/Zram#Using_zram-generator) instructions that should work for most distros.
> - See the Arch Wiki for [swap file creation](https://wiki.archlinux.org/title/Swap#Swap_file_creation) instructions. Btrfs users, follow [these instructions](https://wiki.archlinux.org/title/Btrfs#Swap_file). Bazzite users, follow [these instructions](https://docs.bazzite.gg/Advanced/swapfile/).
> - Verify your configuration with `zramctl` and `swapon --show`.
> - With the zstd compression algorithm, you can experiment with higher zram amounts, ie: `zram-size = ram * 1.5`

### Using zram-generator  
The `zram-generator` or `systemd-zram-generator` package must be installed and requires a configuration text file. Many distros use zram-generator by default. Use a text editor to modify the existing file or create your own file in `/etc/systemd` named `zram-generator.conf`.  
Copy this example:
```
## /etc/systemd/zram-generator.conf

[zram0]
zram-size = ram
compression-algorithm = zstd
```


### Swap file 
If you prefer not to use zram, a swap file will need to be [configured](https://wiki.archlinux.org/title/Swap#Swap_file). Btrfs users please follow the [Btrfs instructions](https://wiki.archlinux.org/title/Btrfs#Swap_file). We recommend configuring at least a combined 50GB RAM + swap, though more may be needed depending on your system memory usage.
- For 16GB RAM: At least 34GB swap.
- For 32GB RAM: At least 18GB swap.
- For 64GB RAM: Any size swap file.


## Nvidia Cache

{: .tip }
> If you've installed the game via our [LUG Helper](/Tips-and-Tricks#how-to-run-the-lug-helper), these settings are pre-configured for you.

By default Nvidia has a combined cache for all games. As the cache fills up from other games, Star Citizen's shaders may get deleted leading to poor FPS. We recommend giving SC its own persistent cache by adding the following environment variables:
```
__GL_SHADER_DISK_CACHE=true
__GL_SHADER_DISK_CACHE_PATH="/path/you/want/for/your/cache"  (example: /home/games/star-citizen/nvidiacache)
__GL_SHADER_DISK_CACHE_SKIP_CLEANUP=true
```


## Mesa (AMD/Intel) Shader Cache

{: .tip }
> If you've installed the game via our [LUG Helper](/Tips-and-Tricks#how-to-run-the-lug-helper), these settings are pre-configured for you.

Mesa can be given its own persistent shader cache by adding the following environmental variables:
```
MESA_SHADER_CACHE_DIR="/path/you/want/for/your/cache"  (example: /home/games/star-citizen/amdcache)
MESA_SHADER_CACHE_MAX_SIZE=10G
```

## Resizeable Bar - ReBar
ReBar is a PCI Express feature that lets your CPU access the GPU memory buffer at once instead of in smaller chunks  
Enabling ReBar in your UEFI BIOS settings following your manufacturer's instructions may improve frame-times
1. Disable CSM (Compatibility Support Module)
2. Enable Resizeable Bar or Above 4G Encoding. These are the same thing


## Optiscaler
OptiScaler is a tool that lets you manage up-scaling and frame generation in games
- Use the [LUG Helper](/Tips-and-Tricks#how-to-run-the-lug-helper) to switch to an [Experimental LUG Wine](/Tips-and-Tricks#how-to-add-a-wine-runner)
- Download [optiscaler nightly](https://github.com/optiscaler/OptiScaler-nightly/releases)
- Extract all the files to your [game install](/Tips-and-Tricks#where-is-my-wine-prefix-where-is-my-liveptu-directory)'s `Bin64` directory 
- Edit the Optiscaler.ini set `vulkan = true` and `VulkanExtensionSpoofing = true`
- In a terminal run `chmod +x  ./setup_linux.sh`
- In a terminal execute `./setup_linux.sh`, pick all the default options
- Select DLSS in game for upscaler
- Press the insert key and select FSR 4.1.2 from the dropdown


## Feral GameMode

For most configurations, Gamemode does not seem to result in significant performance benefits. If you wish to experiment with its capabilities, install `gamemode` from your package manager, then refer to the Gamemode [repository](https://github.com/FeralInteractive/gamemode) for configuration instructions.

Use the LUG Helper to [edit your launch script](/Tips-and-Tricks#how-to-edit-the-launch-script) and add `gamemoderun` to the beginning of your launch command.


## CPU scaling on Laptops

When configuring kernel [schedulers](https://www.kernel.org/doc/Documentation/cpu-freq/governors.txt) on a mobile device, the `Performance` scheduler will hint that the CPU should always run at the maximum frequency.

Dell laptops with Intel CPUs may have other factors that influence CPU frequency scaling:
- If the laptop is thermal-limited or power-limited, the CPU and GPU will fall to a lower frequency when it hits the limit.
- You can try to configure these settings in the BIOS or via [SMBIOS](https://www.dmtf.org/standards/smbios). On Ubuntu distributions, this utility is provided by the `smbios-utils` package.

**Solution for affected laptops:**

If changing the kernel scheduler between `Performance` and the various demand-based schedulers doesn't affect CPU frequency scaling for your laptop, try setting the SMBIOS thermal mode to `cool-bottom`. This mode behaves similarly to the `Conservative` kernel governor, gradually incrementing/decrementing the CPU frequency to stabilize the framerate.
- Using the SMBIOS utility on Ubuntu, the command is `sudo smbios-thermal-ctl --set-thermal-mode=cool-bottom`
