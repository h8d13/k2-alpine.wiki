# Using `doas` on Alpine

You can use the default `adduser` for specific services. 
> This is useful for example if you want to give it just access to specific commands/rights. 

Altho I've already set this up in such a way that you should already have a user from the get-go for your Desktop Env. 
> ⚠️ The script just exits if you didn't create one. 

Here are the most important things to look-out for when playing around with profiles:

`/etc/doas.d/doas.conf` for full permissions

```
echo 'permit :wheel' > /etc/doas.d/doas.conf 
adduser joe wheel 
su -l joe # -l is login shell, and as joe
```

---
# Passwords

`/etc/passwd` for shells
You can also edit the file manually with editor of choice. 

`passwd joe`
Then enter you password 2x to change it. 

---
# Shells

You can open a user shell by right clicking new tab and select `Built-in`.

![image](https://github.com/user-attachments/assets/a386499d-5e63-4b64-b12a-2d27422bb4c1)

You can also type `zsh` for a better experience 👍 

# Using `sudo` on Arch

It's pretty much 100% the same on Arch but will be sudo and /etc/sudoers file.

But I've taken the liberty of doing that for you. You will need to change pw yourself using `passwd root` and `passwd joe`

