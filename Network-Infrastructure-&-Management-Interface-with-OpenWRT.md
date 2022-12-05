# The Requirement of a Router
The core of this project is capturing and streaming images over the network. Achieving consistent transfer of images with minimal latency is optimal over a wired network. This will also help capture images at the maximum framerate possible by the camera and transfer them over the network without any glitches. 

The easy solution is an off-the-shelf router+swtich+AP(Access Point) device where both the client and server Raspberry Pi's can be plugged in and are ready to go. But, a Raspberry Pi can be used as a router with router firmware. [OpenWRT](https://openwrt.org/) is one of the popular firmware available for the Raspberry pi and is extremely versatile. 

The firmware is available as a pre-built [image](https://openwrt.org/toh/raspberry_pi_foundation/raspberry_pi) or it can also be built from [source](https://openwrt.org/docs/guide-developer/toolchain/use-buildsystem), similar to using Buildroot. 
# Why OpenWRT
* OpenWRT is open-source and is implemented on base Linux. 
* It allows us to install any other packages and run additional software like MQTT brokers, Management software / Dashboards.
* There is good community support to help set up the firmware. 
* Pre-built images are available.
# Configuring OpenWRT for the Project
![Router Configuration](https://user-images.githubusercontent.com/18268460/205519570-3b8f0668-6a90-4c1c-97f6-148a9a256fe3.jpg)
# Running Additional Software on the Router
# Management Interface with TCP Socket 
![management_port](https://user-images.githubusercontent.com/18268460/205520316-4a42a2cc-fdb4-47f9-856a-4d06e95a9fba.jpg)
