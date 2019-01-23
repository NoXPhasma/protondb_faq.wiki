Some native games needing on distros like Arch tweaks to run them.

- Borderlands 2

Arch: use "Steam Native"

Solus: Startparameter: `-nostartupmovies -nomovies`

- Torchlight 2

Arch & Gentoo: Startparameter: `LD_PRELOAD=~/.local/share/Steam/ubuntu12_32/steam-runtime/amd64/usr/lib/x86_64-linux-gnu/libfontconfig.so.1 %command%`

- Euro Truck Simulator 2

Arch & Gentoo: Startparameter: `LD_PRELOAD=~/.steam/steam/steamapps/common/Euro\ Truck\ Simulator\ 2/bin/linux_x64/libsteam_api.so`