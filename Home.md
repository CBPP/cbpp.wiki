Welcome to the cbpp wiki!


## Apt sources for #!++ 13

```
/etc/apt/sources.list.d/cbpp.sources

Types: deb
URIs: https://packages.crunchbangplusplus.org/trixie/
Suites: trixie
Components: main 
Signed-By: /etc/apt/trusted.gpg.d/cbpp13.key.asc 

/etc/apt/sources.list.d/debian.sources

# Modernized from /etc/apt/sources.list
Types: deb deb-src
URIs: http://deb.debian.org/debian/
Suites: trixie trixie-update trixie-security
Components: main non-free contrib 
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

```

#!++ apt key

```
wget -qO - http://packages.crunchbangplusplus.org/cbpp13.key | sudo tee /etc/apt/trusted.gpg.d/cbpp13.key.asc
```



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
