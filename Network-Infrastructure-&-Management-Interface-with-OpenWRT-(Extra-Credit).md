# The Requirement of a Router
The core of the project is streaming image data over the network and achieving optimal performance. The performance metric we've set for ourselves is an image capture and smooth playback on the LED matrix at the maximum FPS of the Camera. 
This requires that the network latencies are minimum and consistent. A wired network for the Pi's is the clear way to go. 
The easy solution is to procure an off-the-shelf Router with Switch and AP functionality. 
Alternatively, a Raspberry Pi can be used as a Router with additional hardware and appropriate network firmware. 
OpenWRT is one of the popular router firmware, which can be used with Raspberry Pi. 
# Why OpenWRT
* Similar to a Buildroot Linux setup, OpenWRT for Raspberry Pi is a barebones Linux Image with networking firmware as a part of it. It is available as [prebuilt images](https://openwrt.org/toh/raspberry_pi_foundation/raspberry_pi) and can also be [compiled from source](https://openwrt.org/docs/guide-developer/toolchain/use-buildsystem). 
# Configuring OpenWRT for the Project
![Router Configuration](https://user-images.githubusercontent.com/18268460/205519570-3b8f0668-6a90-4c1c-97f6-148a9a256fe3.jpg)
# Running Additional Software on the Router
# Management Interface with TCP Socket 
![management_port](https://user-images.githubusercontent.com/18268460/205520316-4a42a2cc-fdb4-47f9-856a-4d06e95a9fba.jpg)
