# How to install development and testing tools

Please note this guide is optional. Only need to follow if you want to use your personal computer for development in ROS 2 & TAO Toolkit. 
You always have the option to use the pre-configured virtual servers through the Uni Server Pool.

All our development takes place within a Docker environment under Ubuntu 22.04.  
Follow the steps in each guide sequentially and do NOT skip any steps.

## ROS 2 Setup:

### Minimum Hardware Requirements:
* CPU: Intel Core 8th Gen or newer / AMD Ryzen 2nd Gen or newer with at least 4+ Cores (**8+ Recommended**)
* Please note that Apple computers with M-Series chips (M1,M2,M3 etc.) or Windows computers with ARM Chips (i.e. Snapdragon) are NOT supported 
* RAM: 16GB Minimum (**32GB+ recommended)
* GPU (for general development / ROS 2): Any GPU (Integrated Graphics is fine)
* SSD: 250GB free space for all dev tools. More will be required if you are dual booting Windows & Ubuntu

### 1. Install Ubuntu 22.04:
Ubuntu 22.04 is required for correct operation of ROS 2 Humble, TAO Toolkit and other frameworks.

**Untested:** Ubuntu 22.04 can be installed under Windows 10 64-bit or Windows 11 using Windows Subsystem for Linux 2 (WSL2), however configuring ROS 2, Docker and other tools are difficult and buggy as of Mar 2024. Worth revisiting in the future as WSL 2 compatibility improves.

**Download here:** https://releases.ubuntu.com/jammy/

**Install guide:** 
* You will likely want to keep Windows installed on your laptop. In that case follow a guide to dual-boot (install side-by-side). Highly [recommend this guide](https://itsfoss.com/install-ubuntu-1404-dual-boot-mode-windows-8-81-uefi/).
* If you are installing Ubuntu standalone (i.e no Windows) use this guide: https://ubuntu.com/tutorials/install-ubuntu-desktop
* There are many options to create a bootable usb. [Ventoy is an awesome tool](https://www.ventoy.net/en/download.html) that allows you to drag and drop bootable ISO's on to a drive and choose which one to boot from at startup. Ventoy setup guide: https://www.ventoy.net/en/doc_start.html

### 2. Install Docker Engine (CE)
Note: Docker Desktop is not supported.

**Install guide**
* Follow instructions here: https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository. Do NOT install Docker Desktop for Linux. 
* After installation, test using the provided hello-world image.

### 3. Pull ROS 2 Humble Image
**Install Guide**
1. Open a terminal (shortcut: `Ctrl + Alt + T`) and check that Docker service is running using the command 
```
docker info
```
2. Pull ROS 2 Image:
```
docker pull osrf/ros:humble-desktop-full
```
3. Check that ROS 2 Image pulled:
```
docker images
```
You should see output:
![image](https://github.com/wrongwright/western-autonomous/assets/59275389/a83753b1-e9de-41a6-b2e2-b41cb90956b4)
4. Spin up ROS 2 Container


## Install NVIDIA TAO Toolkit
NVIDIA TAO Toolkit is used for train our Computer Vision Model is a key part of our Perception Module. There are several dependencies which need to be installed first.

### Minimum Hardware Requirements:
* CPU: Intel Core 8th Gen or newer / AMD Ryzen 2nd Gen or newer with 8+ Cores
* Please note that Apple computers with M-Series chips (M1,M2,M3 etc.) or Windows computers with ARM Chips (i.e. Snapdragon) are NOT supported 
* RAM: 16GB Minimum (**32GB+ Highly recommended**)
* GPU: Nvidia RTX 2080 Ti / 3070 or better (min 8GB VRAM). **Note:** AMD/Intel GPUs are unsupported
* SSD: 500GB for all the development frameworks and tools. Recommend 1TB or more if you are dual booting Windows & Ubuntu

### Install Ubuntu 22.04 + Docker
*Follow ROS 2 guide above

### Install Nvidia Container-Toolkit
*Follow guide here

