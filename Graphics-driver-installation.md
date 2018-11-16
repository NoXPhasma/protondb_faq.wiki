#### Stable driver

If you cant decide between Mesa´s & AMD´s Vulkan Driver then watch some [RADV vs AMDVLK](https://www.phoronix.com/scan.php?page=search&q=AMDVLK) by Phoronix

#### AMD

Arch: Here you can choose between [Mesa`s](https://www.mesa3d.org) and [AMD´s Vulkan Driver](https://github.com/GPUOpen-Drivers/AMDVLK)

Mesa´s Vulkan Driver (Recommended)

```
sudo pacman -S vulkan-radeon lib32-vulkan-radeon lib32-mesa lib32-vulkan-icd-loader vulkan-tools
```
AMD´s Vulkan Driver 

There are two ways to get AMDVLK
##
#### Way 1: Build [amdvlk-git](https://aur.archlinux.org/packages/amdvlk-git/) & [lib32-amdvlk-git](https://aur.archlinux.org/packages/lib32-amdvlk-git/) from AUR
##
#### Way 2: Use our built packages (Last built 11.13.2018 Version 2.0.61)
```
sudo pacman -S lib32-vulkan-icd-loader wget
wget https://github.com/CrackedCrafterz/AMDVLK-Arch/raw/master/amdvlk-git-r52.4730177-1-x86_64.pkg.tar.xz
wget https://github.com/CrackedCrafterz/AMDVLK-Arch/raw/master/lib32-amdvlk-git-r52.4730177-1-x86_64.pkg.tar.xz
sudo pacman -U ./amdvlk-git-r52.4730177-1-x86_64.pkg.tar.xz lib32-amdvlk-git-r52.4730177-1-x86_64.pkg.tar.xz
```

##
Ubuntu 18.04: Here you can choose between [Mesa`s](https://www.mesa3d.org) and [AMD´s Vulkan Driver](https://github.com/GPUOpen-Drivers/AMDVLK)

Mesa´s Vulkan Driver (Recommended)

```
sudo add-apt-repository ppa:paulo-miguel-dias/pkppa
sudo apt update
sudo apt install mesa-vulkan-drivers mesa-vulkan-drivers:i386
```
AMD´s Vulkan Driver

Install the Debian Package directly from AMD [here](https://github.com/GPUOpen-Drivers/AMDVLK/releases)


##
Ubuntu 18.10

```
sudo apt install mesa-utils
sudo apt install libvulkan1 mesa-vulkan-drivers vulkan-utils
```
##
#### Nvidia

Arch: Here you can choose between version 396 & 410. We recommend 396 because it have trasform feedback and stream support.

##### Nvidia 396

Install nvidia-vulkan, nvidia-vulkan-utils, lib32-nvidia-vulkan-utils from AUR


##### Nvidia 410 does not include [trasform feedback and stream support!](https://github.com/doitsujin/dxvk/issues/695)
```
sudo pacman -S lib32-nvidia-utils lib32-opencl lib32-nvidia nvidia nvidia-utils
```
##
Ubuntu 18.04/18.10: Here you can choose between version 396 & 410. We recommend 396 because it have trasform feedback and stream support

##### Nvidia 396

```
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt update
sudo apt install nvidia-driver-396
```

Nvidia 410 does not include [trasform feedback and stream support](https://github.com/doitsujin/dxvk/issues/695)!
```
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt update
sudo apt install nvidia-graphics-drivers-410
```

##
#### Intel

Arch:
```
sudo pacman -S lib32-vulkan-intel vulkan-intel lib32-mesa lib32-vulkan-icd-loader vulkan-tools
```

Ubuntu 18.10:
```
sudo apt install mesa-utils
sudo apt install libvulkan1 mesa-vulkan-drivers vulkan-utils
```

Ubuntu 18.04:
```
sudo add-apt-repository ppa:paulo-miguel-dias/pkppa
sudo apt update
sudo apt install mesa-vulkan-drivers mesa-vulkan-drivers:i386
```
##

### Beta/Development driver

##### Installation at your own risk!
##
#### AMD

Arch: Install mesa-git from this [Repo](https://wiki.archlinux.org/index.php/unofficial_user_repositories#mesa-git) .

Ubuntu 18.04:
```
sudo add-apt-repository ppa:oibaf/graphics-drivers
sudo apt dist-upgrade
sudo apt install mesa-vulkan-drivers mesa-vulkan-drivers:i386
```
Ubuntu 18.10

```
sudo add-apt-repository ppa:oibaf/graphics-drivers
sudo apt update
sudo apt install libvulkan1 mesa-vulkan-drivers vulkan-utils
```

##
##### Intel

Arch 

```
Install mesa-git from this [Repo](https://wiki.archlinux.org/index.php/unofficial_user_repositories#mesa-git)
```

Ubuntu 18.10:
```
sudo add-apt-repository ppa:oibaf/graphics-drivers
sudo apt update
sudo apt install libvulkan1 mesa-vulkan-drivers vulkan-utils
```

Ubuntu 18.04:
```
sudo add-apt-repository ppa:paulo-miguel-dias/pkppa
sudo apt dist-upgrade
sudo apt install mesa-vulkan-drivers mesa-vulkan-drivers:i386
```
##
To check if vulkan is working execute the command: `vulkaninfo`

Here is an [Example](https://raw.githubusercontent.com/NoXPhasma/protondb_faq/master/VulkaninfoExample.png) how it should look.

If you get: Cannot create Vulkan instance. Try to restart your PC. If the error still occur and you are really sure that all packages are installed, ask in our [Discord](https://discord.gg/uuwK9EV) for more help.