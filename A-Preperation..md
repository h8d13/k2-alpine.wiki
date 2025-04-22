# Prereqs

What to look out for. 

So 2 drives: 1 usb. 

Check in bios if it's UEFI or Legacy. 
And check storage type. 

In this second case I use a UEFI compatible board so I use rufus as so:

![image](https://github.com/user-attachments/assets/ed1e32ca-7e08-4563-b186-16f3a90d338e)

> When prompted press dd mode (last tick box). 
> Also when the green bar is done, click close and eject properly if possible. 

Disable secure boot in BIOS. 

Also make sure you keep the drive activated but last in boot order (to overwrite it). 

Turn off the device, then plug in the USB, then turn it back on. This triggers a probe internally. 

![image](https://github.com/user-attachments/assets/2018e3d3-274c-4fed-ace6-e43c35cb210d)

As you can see here the mode defaulted to RST again which just won't work. Make sure it's something Alpine can work with. 

[More details](https://github.com/h8d13/k2-alpine/tree/master/utils/bobw)