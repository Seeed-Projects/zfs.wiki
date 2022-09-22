# Introduction
This is a setup guide on how to compile and install ZFS on Jetson NX module.

# Prerequisite

## Hardware

* reSever J2032 with Jetson NX module
* a couple of hard drives

## Software

* OS on reServer J2032: Seeed Studio Stock Jetpack 4.6.2 for reSever J2032

# Setup Guide
## Compile and install ZFS from Source

### Install Dependencies

``` bash
sudo apt install -y alien autoconf automake build-essential dkms fakeroot gawk gdebi-core libacl1-dev libaio-dev libattr1-dev libblkid-dev libdevmapper-dev libelf-dev libselinux-dev libssl-dev libtool libudev-dev nfs-kernel-server python3 python3-dev python3-cffi python3-setuptools uuid-dev zlib1g-dev
```

### Clone ZFS Sources

#### STEP 1: Clone repo
```bash
git clone https://github.com/peterpanstechland/zfs.git
```

#### STEP 2: Preparation
```bash
cd zfs
sh autogen.sh
./configure
```

#### STEP 3: Compile and Install

```bash
make -s -j$((`nproc`-1))
sudo make install
```

#### STEP 4: Post setup

```bash
sudo ldconfig
sudo depmod
sudo modprobe zfs
```
#### STEP 5: Start ZFS  services:

```bash
sudo systemctl enable --now zfs-import-cache.service
sudo systemctl enable --now zfs-import-scan.service
sudo systemctl enable --now zfs-import.target
sudo systemctl enable --now zfs-mount.service
sudo systemctl enable --now zfs-share.service
sudo systemctl enable --now zfs-zed.service
sudo systemctl enable --now zfs.target
```

#### STEP 6 : Test the Installation

```bash
zpool status
```


# REFERENCE
Thanks Simeon Trieu for his Medium Article [A Gentle Introduction to ZFS, Part 1: Compiling ZFS on Ubuntu 18.04 (aarch64)](https://simeontrieu.medium.com/a-gentle-introduction-to-zfs-on-ubuntu-18-04-aarch64-67177ba2db4a).
