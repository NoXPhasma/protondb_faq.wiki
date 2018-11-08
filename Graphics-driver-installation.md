#### Stable driver
#### AMD

Arch/Manjaro/Antergos:
```
sudo pacman -S vulkan-radeon lib32-vulkan-radeon lib32-mesa lib32-vulkan-icd-loader vulkan-tools
```

Ubuntu 18.04:
```
sudo add-apt-repository ppa:paulo-miguel-dias/pkppa
sudo apt update
sudo apt install mesa-vulkan-drivers mesa-vulkan-drivers:i386
```
Ubuntu 18.10

```
sudo apt install mesa-utils
sudo apt install libvulkan1 mesa-vulkan-drivers vulkan-utils
```
##
#### Nvidia

Arch/Manjaro/Antergos:
```
sudo pacman -S lib32-nvidia-utils lib32-opencl lib32-nvidia nvidia nvidia-utils
```

Ubuntu 18.10:

### Nvidia 396

```
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt update
sudo apt install nvidia-driver-396
```

### Nvidia 410 does not include [trasform feedback and stream support](https://github.com/doitsujin/dxvk/issues/695)!
```
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt update
sudo apt install nvidia-graphics-drivers-410
```

Ubuntu 18.04:
```
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt update
sudo apt install nvidia-graphics-drivers-410
```
##
#### Intel

Arch/Manjaro/Antergos:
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

Arch: Build [mesa-git](https://aur.archlinux.org/packages/mesa-git/) & [llvm-svn](https://aur.archlinux.org/packages/llvm-svn/) with a [AUR helper](https://wiki.archlinux.org/index.php/AUR_helpers).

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
#### Nvidia


Arch/Manjaro/Antergos:
```
-
```

Ubuntu 18.10:
```
sudo add-apt-repository ppa:graphics-drivers/dev
sudo apt update
sudo apt install nvidia-driver-410
```

Ubuntu 18.04:
```
sudo add-apt-repository ppa:graphics-drivers/dev
sudo apt update
sudo apt install nvidia-driver-410
```
##
##### Intel

Arch/Manjaro/Antergos:
`-`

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