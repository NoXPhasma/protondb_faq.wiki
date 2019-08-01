## Check if your graphic card support´s the vulkan api
Please check [here](https://en.wikipedia.org/wiki/Vulkan_(API)#Compatibility) if your gpu support vulkan in general! if not then your game will be started without DXVK.
##
## Installation

For AMD & Intel we use the vulkan driver's from Mesa.

Click to expand

<details><summary>AMD</summary>
<p>

Note: If you have AMDGPU-Pro installed, then please [uninstall](https://amdgpu-install.readthedocs.io/en/latest/install-installing.html#uninstalling-the-amdgpu-graphics-stack) that driver, it is not recommended for gaming since most game manufacturers rely on mesa, for example: [Life is Strange](https://media.discordapp.net/attachments/494827656236498985/516323363292053530/Bildschirmfoto_vom_2018-11-25_19-43-29.png) with amdgpu-pro is not playable at all.
##

## Arch/Manjaro:

Stable Mesa 19+ & LLVM 8 with [Transform feedback](https://github.com/doitsujin/dxvk/issues/695)

```
sudo pacman -S vulkan-radeon lib32-vulkan-radeon lib32-mesa lib32-vulkan-icd-loader vulkan-tools llvm lib32-llvm lib32-llvm-libs llvm-libs
```
Unstable: Mesa 19+ & LLVM 8+

Add & install the 2 repo's [mesa-git](https://wiki.archlinux.org/index.php/unofficial_user_repositories#mesa-git) & [llvm-svn](https://wiki.archlinux.org/index.php/unofficial_user_repositories#llvm-svn)

##
## Ubuntu 18.04 / Linux Mint 19.x: 

Stable: Mesa 19+ & LLVM 8 with [Transform feedback](https://github.com/doitsujin/dxvk/issues/695)

```
sudo add-apt-repository ppa:paulo-miguel-dias/pkppa
sudo apt update
sudo apt dist-upgrade
sudo apt install mesa-vulkan-drivers mesa-vulkan-drivers:i386
```
Unstable: Mesa 19+ & LLVM 9 with [Transform feedback](https://github.com/doitsujin/dxvk/issues/695)

```
sudo add-apt-repository ppa:paulo-miguel-dias/mesa
sudo apt-get update
sudo apt install mesa-vulkan-drivers mesa-vulkan-drivers:i386
```
##
## Ubuntu 18.10

Stable Mesa 18.2.2 & LLVM 7 does not include [Transform feedback](https://github.com/doitsujin/dxvk/issues/695)!

```
sudo apt install mesa-utils
sudo apt install libvulkan1 mesa-vulkan-drivers vulkan-utils
```
Unstable Mesa 19 & LLVM 9 with [Transform feedback](https://github.com/doitsujin/dxvk/issues/695)

```
sudo add-apt-repository ppa:paulo-miguel-dias/mesa
sudo apt-get update
sudo apt install libvulkan1 mesa-vulkan-drivers vulkan-utils
```

##
## Sabayon: 

Stable: Mesa 19.0.0 & LLVM 7 with [Transform feedback](https://github.com/doitsujin/dxvk/issues/695)

Mesa is alrady installed on sabayon but you need to install the vulkan driver.

```
sudo equo i vulkan-loader --ask
```
##
</p>
</details>

<details><summary>Nvidia</summary>
<p>

Note: You need NVIDIA 410.xx or newer  for the RTX 2000 Series
##

## Arch:

Nvidia 418 and newer with [Transform feedback](https://github.com/doitsujin/dxvk/issues/695)
```
sudo pacman -S lib32-nvidia-utils lib32-opencl lib32-nvidia nvidia nvidia-utils
```
##
## Ubuntu 18.04 / 18.10 / Linux Mint 19.x: 
Here you can choose between version 396 & 410. We recommend 396 because it have trasform feedback and stream support

##### Nvidia 396

```
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt update
sudo apt install nvidia-driver-396
```

#### Nvidia 415 with [Transform feedback](https://github.com/doitsujin/dxvk/issues/695)
```
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt update
sudo apt install nvidia-graphics-drivers-415
```
##
</p>
</details>

<details><summary>Intel</summary>
<p>

## Arch:
```
sudo pacman -S lib32-vulkan-intel vulkan-intel lib32-mesa lib32-vulkan-icd-loader vulkan-tools llvm lib32-llvm lib32-llvm-libs llvm-libs
```

## Ubuntu 18.10:

Unstable Mesa 19 & LLVM 8 with [Transform feedback](https://github.com/doitsujin/dxvk/issues/695)

```
sudo add-apt-repository ppa:oibaf/graphics-drivers
sudo apt-get update
sudo apt install libvulkan1 mesa-vulkan-drivers vulkan-utils

```

## Ubuntu 18.04 / Linux Mint 19.x:

Stable: Mesa 18.3 & LLVM 7 with [Transform feedback](https://github.com/doitsujin/dxvk/issues/695)

```
sudo add-apt-repository ppa:paulo-miguel-dias/pkppa
sudo apt update
sudo apt install mesa-vulkan-drivers mesa-vulkan-drivers:i386
```
</p>
</details>

##
## Check if vulkan works
To check if vulkan is working execute the command: `vulkaninfo`

Here is an [Example](https://raw.githubusercontent.com/NoXPhasma/protondb_faq/master/VulkaninfoExample.png) how it should look.

If you get: Cannot create Vulkan instance. Try to restart your PC. If the error still occur and you are really sure that 
all packages are installed, ask in our [Discord](https://discord.gg/uuwK9EV) for more help.