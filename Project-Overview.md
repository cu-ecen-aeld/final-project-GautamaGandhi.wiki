# Overview
The project aims to stream images over a socket connection and render them on a LED matrix. The streaming works on a client-server model where the server captures the images from a USB Camera. The images are transferred to the client over a socket connection. This image data is rendered on the LED matrix. The image data is processed on the server to match the spec of the LED matrix before transmission.
The client and server applications are a part of minimal Linux images built using Buildroot. These images are deployed on Raspberry Pis.

**Update:**
A third Raspberry Pi running OpenWRT is used as a router to enable wired/wireless communication. Additionally this Raspberry Pi also serves as a management server which controls the client and server. 

## Project Goals
1. Building custom Linux images for hardware using Buildroot 
2. Successfully capturing image data using a camera
3. Establishing a client-server communication to stream captured image data
4. Rendering the image on an RGB matrix display

## Stretch Goals
1. Building a Raspberry Pi router using OpenWRT firmware and using it as the network infrastructure. 
2. Setting up management interface UI to allow for additional control of server and client. 

## Project Motivation
1. Understanding the kernel build process for hardware platforms.
2. Effectively utilise open-source Kernel modules and application code.
3. Enhance our Linux System Programming skills 
4. Getting a better understanding of the topics discussed as part of the coursework (socket programming, device drivers, file operations)

# Block Diagram
![aesdprojectflat](https://user-images.githubusercontent.com/18268460/205515031-5ecc1799-01a3-41e3-9708-810fa8aeef26.jpg)

# Target Build System
We plan to use Buildroot as the build system for our project.

# Hardware Platform
We plan on using Raspberry Pi 4B as the hardware platform for our project.
Additionally, a Raspberry Pi 3B+ has been used to run OpenWRT Router Firmware

# Open Source Projects Used
- WS2812 Userspace Driver - https://github.com/jgarff/rpi_ws281x
- Image Resizing Library -  http://github.com/nothings/stb
- OpenWRT Router Firmware - https://openwrt.org/
- Node-RED - https://nodered.org/ 

# Previously Discussed Content
- Custom Linux Image build creation using Buildroot (Assignments 4, 5, 7, 8 and 9)
- Socket Programming (Assignments 5 and 6)
- Linux Device Drivers (Assignments 7, 8 and 9)

# New Content
- Building a Linux image for the hardware platform
- Interfacing an RGB LED matrix using GPIO
- Interfacing Camera Driver
- Socket client implementation

# Shared Material
NA

# Source Code Organization

Buildroot Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-neohere97

Application code will be hosted at https://github.com/cu-ecen-aeld/final-project-GautamaGandhi

# Future Work
The following contains the future work which was an earlier part of the stretch goal for the project. 
1. Implementation of Linux Kernel Module for the WS2812 LED matrix (Implementing 1 wire protocol) (Mechanism)
2. Adding a User Space library to accompany the Kernel module (Policy)

# Group Overview
## Team project members:
Gautama Gandhi (Embedded Firmware Engineer) (Email: gaga4723@colorado.edu)
- WS2812 RGB LED Matrix Interface
- Hardware Circuit Setup
- Socket Client Implementation

Chinmay Shalawadi (Embedded Firmware Engineer) (Email: chsh1552@colorado.edu)
- Buildroot Setup with Raspberry Pi
- Socket Server Implementation
- Camera Driver Interface

# Schedule Page
The project schedule can be viewed at [Schedule](https://github.com/cu-ecen-aeld/final-project-GautamaGandhi/wiki/Project-Schedule)