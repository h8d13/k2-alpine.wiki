# Using Flatpak
> Flatpak is a software utility tool that uses bubblewrap to isolate apps from your host system. 
Do not use root shells as that would be counter-productive.
As a user Konsole (not root) do the following:

You can open a user shell by right clicking new tab and select `Built-in`.

![image](https://github.com/user-attachments/assets/a386499d-5e63-4b64-b12a-2d27422bb4c1)

Find thousands of apps [Flathub](https://flathub.org) 

`$ doas apk add flatpak`

Then add the main Flathub repo. 

`$ doas flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo`

Then simply uses flatpak commands such as 

`$ doas flatpak search minecraft`

`$ doas flatpak install com.mojang.Minecraft`

`$ doas flatpak run com.mojang.Minecraft`

Flatpak will give you pretty bad performance for games. It made more as something for GUI apps to run in isolation.

----
# GPU Drivers

[mesa-dri-gallium](https://pkgs.alpinelinux.org/packages?name=mesa-dri-gallium&branch=edge&repo=&arch=x86_64&maintainer=)

For necessary Mesa drivers.
```
$ doas apk add pciutils
$ lspci | grep "3D"
```

This should return your graphics card. 

For Nvidia it will be abit of a struggle (or straight up impossible, support dropped as of December 2024 for Musl). 

Now if you're on amd, well let's have some fun.

