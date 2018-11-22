
Please check [here](https://en.wikipedia.org/wiki/Vulkan_(API)#Compatibility) if your gpu support vulkan in general! if not then [try to play the game without vulkan](https://github.com/NoXPhasma/protondb_faq#my-graphic-card-donsnt-support-vulkan-what-can-i-do-now)

#### Stable driver

#### AMD

Arch: 

```
sudo pacman -S vulkan-radeon lib32-vulkan-radeon lib32-mesa lib32-vulkan-icd-loader vulkan-tools
```

##
Ubuntu 18.04: 

```
sudo add-apt-repository ppa:paulo-miguel-dias/pkppa
sudo apt update
sudo apt install mesa-vulkan-drivers mesa-vulkan-drivers:i386
```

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