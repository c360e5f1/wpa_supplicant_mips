# Overview
This document explains how to setup a Debian chroot environment to build wpa_supplicant for mips architecture to be used in EdgeOS 3 / Debian Stretch. I wrote this document during a device upgrade from EdgeOS 2 to EdgeOS 3. This was run in Debian under WSL in Windows 11, but should work for any modern Debian based distribution. 

## Start by installing qemu and debianbootstrap
`sudo apt install binfmt-support qemu-system qemu-user-static debootstrap`

## bootstrap stretch mips
`sudo debootstrap --foreign --arch mips stretch ./stretch-mips https://archive.debian.org/debian/`

## copy qemu binary over to boostrapped environment
`sudo cp -v /usr/bin/qemu-mips-static ./stretch-mips/usr/bin`

## Run second stage of debootstrap
`sudo DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true LC_ALL=C LANGUAGE=C LANG=C chroot stretch-mips /debootstrap/debootstrap --second-stage`

## Run post-install scripts
`sudo DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true LC_ALL=C LANGUAGE=C LANG=C chroot stretch-mips dpkg --configure -a`

## chroot into the new environment:
`sudo chroot stretch-mips /bin/bash`

## configure locales:
`apt install locales`
`dpkg-reconfigure locales`

## install build dependencies
`apt install vim build-essential libssl-dev libdbus-1-dev libnl-3-dev libnl-genl-3-dev libnl-route-3-dev`

## create default configuration
`cp defconfig .config`

## edit config in `wpa_supplicant/.config` and disable `MACsec`
```
# MACsec
#CONFIG_MACSEC=n
```
```
# Driver interface for Linux MACsec drivers
#CONFIG_DRIVER_MACSEC_LINUX=y
```
# Sources and References
* https://lochnair.net/2016/10/05/build-environment-for-mips/
