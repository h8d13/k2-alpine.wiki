# Using Flatpak
> Flatpak is a software utility tool that uses bubblewrap to isolate apps from your host system. 

Find thousands of apps [Flathub](https://flathub.org) 

`$ apk add flatpak`

Then add the main Flathub repo. 

`$ flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo`

Then simply uses flatpak commands such as 

`$ flatpak search minecraft`

`$ flatpak install com.mojang.Minecraft`

`$ flatpak run com.mojang.Minecraft`

Flatpak will give you pretty bad performance for games. It made more as something for GUI apps to run in isolation.

----


