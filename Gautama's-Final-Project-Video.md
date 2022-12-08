# Overview
This page provides an overview of Gautama Gandhi's contribution to the AESD Final Project-Image Streaming and Rendering on LED matrix.

# Video Outline
The demo video can be found [here](https://youtu.be/EN64cxWNQuk).

**The video demonstrates:**
* Project Overview
* Adding custom packages to the Raspberry Pi build.
* Demonstrate the functionality of the WS2812b LED matrix.
* Demonstrate image render on the matrix.
* Introduction to using mmap to access hardware registers.
* Hardware Demo

## Challenges
The challenges I faced in this project were:
* Adding internet connectivity via Wifi to the build for Raspberry Pi 4. The Raspberry Pi 4 was unable to connect to Wifi on booting up and the relevant packages were not visible despite being present in the buildroot/output/build folder. This was resolved by deleting the corresponding package from the buildroot/output/build folder and rebuilding the image.
* Understanding the WS281x library and rendering an image was a challenge. This involved creating a dummy 16x16 image using MATLAB and redistribution of the R, G and B data (uint8_t) to match the format of the LED matrix. This logic had to be further adjusted based on buffer format received from the socket.
* Synchronization between the management socket and the data socket was a challenge. This involved changing the code structure to make the management socket run on the main thread and the data socket be spawned at will in a new thread based on the command received from the management socket.

## Lessons Learned
The lessons I learnt from this project are:
* Creating a bootable custom Linux image using Buildroot and verifying its use on the hardware.
* Adding custom packages to the root filesystem and enabling internet connectivity via Wifi to the build.
* Learnt about networking across hardware platforms using socket communication.
* Using the WS281x APIs to render images and any other data onto an LED matrix.
* Use of mmap system call to map physical addresses to virtual address space of a process. This was used to access hardware peripheral registers from the userspace application.