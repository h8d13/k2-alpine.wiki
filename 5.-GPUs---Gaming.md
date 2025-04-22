# 3D Graphics

## Intro
```
$ doas apk add pciutils
$ lspci | grep "3D"
```
This should return your graphics card. 

## Nvidia

For Nvidia it will be abit of a struggle (or straight up impossible, support dropped as of December 2024 for Musl). 

But we have included the Arch module in utils/bobw [More info here](https://github.com/h8d13/k2-alpine/wiki/Musl-to-Libc-%E2%80%90-Arch)

`pacman -S nvidia nvidia-settings lib32-nvidia-utils nvidia-prime mesa lib32-mesa`
Reboot. Then `nvidia-smi` to check. 

Then you will need to `prime-run x`

### Steam 

Add to launch command `prime-run %command%` 
Or it will not use the nvidia GPU. 

Also if steam itself is crashing on repeat use `stream --reset`

In your steam settings > Downloads:

Shader pre-caching / Allow background

Or it will take years to launch games.

### Minecraft 

I also like to do this with minecraft so that you can use f3 menu to see FPS and GPU being used. 

`pacman -S prismlauncher`

You will need a mojang account. 

Worse yet if you have a Intel Integrated Graphics Card too, then you'll need to do more things.

First would be to force x11. 

For xorg see: [ArchXorg](https://wiki.archlinux.org/title/Xorg) 

To check if you did this right you can `echo $XDG_SESSION_TYPE`

The game under wayland might feel smooth for a bit but then will start burning :fire: I bet you can't wait to throw that card out the window and go red team. :red_circle: 

## AMD

[Mesa-dri-gallium](https://pkgs.alpinelinux.org/packages?name=mesa-dri-gallium&branch=edge&repo=&arch=x86_64&maintainer=)

For necessary Mesa drivers, you will need some more installs details soon.

