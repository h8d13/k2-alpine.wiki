# The simple solution

Well since I wanted an Alpine base for how clean and simple it is to configure, on top of rc that is great to configure... 
It also comes with limitations. That is some software that is outright not available. And Nvidia support totally gone (but fuck them). 

So the simple solution was to create a Dual boot with Arch to run libc and Nvidia stuff. 

Hence the creation of the `bobw` module in utils. [Click me](https://github.com/h8d13/k2-alpine/tree/master/utils/bobw)

This will let me build a kind of double OS. 

----

Some things I cannot configure:

## Bridging the gap

There are some configurations I just can't do for people :D 
Connect to the internet `ip link` to see devices. 

```
nmcli device wifi list                      
nmcli device wifi connect "SSID" password "password"  
```
> Note ethernet cables should just work out of the box


----

## GRUB

Once you are happy with your Arch install. You can update Alpine to give you a friendly choice. 
I've made a script so you don't have to do too much but change `sdΣx`

[Script Here](https://github.com/h8d13/k2-alpine/blob/master/utils/bobw/probe.sh)

![image](https://github.com/user-attachments/assets/742ede76-a68c-41c2-abc4-29919237d8a4)

---

## Chroot

The idea is that from Alpine you can quickly also make configuration changes to your Arch install. 

![image](https://github.com/user-attachments/assets/217c1ba5-0ef5-46f9-b5ee-aa8090fafa27)

[Script Here](https://github.com/h8d13/k2-alpine/blob/master/utils/bobw/arch-chroot.sh)

Possibilities here become kind of endless you could update your system or do whatever you need. Then type `exit`.

