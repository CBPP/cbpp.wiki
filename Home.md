Welcome to the cbpp wiki!


## Apt sources for #!++ 12

```
deb https://packages.crunchbangplusplus.org/bookworm bookworm main

deb http://deb.debian.org/debian/ bookworm main contrib non-free non-free-firmware
deb-src http://deb.debian.org/debian/ bookworm main contrib non-free non-free-firmware

deb http://security.debian.org/debian-security bookworm-security main contrib non-free non-free-firmware
deb-src http://security.debian.org/debian-security bookworm-security main contrib non-free non-free-firmware

deb http://deb.debian.org/debian/ bookworm-updates main contrib non-free non-free-firmware
deb-src http://deb.debian.org/debian/ bookworm-updates main contrib non-free non-free-firmware
```

#!++ apt key

```
wget -qO - http://packages.crunchbangplusplus.org/cbpp12.key | sudo tee /etc/apt/trusted.gpg.d/cbpp12.key.asc
```
