# The Requirement of a Router
The core of this project is capturing and streaming images over the network. Achieving consistent transfer of images with minimal latency is optimal over a wired network. This will also help capture images at the maximum framerate possible by the camera and transfer them over the network without any glitches. 

The easy solution is an off-the-shelf router+swtich+AP(Access Point) device where both the client and server Raspberry Pi's can be plugged in and are ready to go. But, a Raspberry Pi can be used as a router with router firmware. [OpenWRT](https://openwrt.org/) is one of the popular firmware available for the Raspberry pi and is extremely versatile. 

The firmware is available as a pre-built [image](https://openwrt.org/toh/raspberry_pi_foundation/raspberry_pi) or it can also be built from [source](https://openwrt.org/docs/guide-developer/toolchain/use-buildsystem), similar to using Buildroot. 
# Why OpenWRT & Hardware used
* OpenWRT is open-source and is implemented on base Linux. 
* It allows us to install any other packages and run additional software like MQTT brokers, Management Software / Dashboards.
* There is good community support to help set up the firmware. 
* Pre-built images are available.

A Raspberry Pi 3B+ was used as the platform for OpenWRT, it has one 100M ethernet port and WiFi Radios which can be set up as an AP. Another USB to Ethernet adapter has been used to set up the secondary ethernet interface. 

# Configuring OpenWRT for the Project
![Router Configuration](https://user-images.githubusercontent.com/18268460/205519570-3b8f0668-6a90-4c1c-97f6-148a9a256fe3.jpg)

Most of the configuration was done by editing the 'network' and 'dhcp' config files under /etc/config/. These changes can also be performed using the online UI Luci.

The networks are setup as shown above;
* Two subnets (192.168.1.x & 192.168.2.x) are set up and tied to the two ethernet interfaces. The WiFi has been tied with the first subnet. 
* There is a DHCP server running on each of these interfaces. 
* To enable routing between the two networks, an IP routing rule has been added. This allows the packets from one subnet to be able to reach the other and vice versa. 
* The WiFi is configured with an SSID and a password.
* The two Raspberry Pis in the project will connect to the two ethernet interfaces and will be assigned IP Addresses. These IP addresses will be configured to be static.

Here is a [YouTube Video](https://youtu.be/_pBf2hGqXL8) with basic setup instructions.
 
# Running Additional Software on the Router
* The opkg package manager can be used to install a lot of the common software and tools like nano, git, sudo, Python, Node.js etc. 
* We used git to clone the [Node-RED](https://nodered.org/) code base and npm was used to build the code. 
* Attempts to install Node-RED via npm weren't successful due to dependency issues. 

Node-RED installation via NPM was not successful with the following command due to dependency issues. 

* npm install node-red

'npm audit fix --force' failed as well. 
Hence the source code for Node-RED was cloned from (https://github.com/node-red/node-red) and the following commands were used to install and build the code. 
1. npm install (install packages)
2. npm run build (build root)
3. npm start (start the node-red sever)

In the above process, we were able to run Node-RED at localhost:1880 on the OpenWRT Raspberry Pi. 

# Management Interface with TCP Socket 
![management_port](https://user-images.githubusercontent.com/18268460/205520316-4a42a2cc-fdb4-47f9-856a-4d06e95a9fba.jpg)
* Node-RED is an event-driven programming interface, the programming is done using GUI elements which represent blocks of code and different blocks of code can be connected together to achieve the required functionality. 
* In our setup, we have a UI with control elements to manage the demo and features. This control/management data is sent over to the client and server over TCP sockets. The client and server implement a secondary management socket on a different thread to receive these messages and act on the main thread which is running the demo. The above diagram shows the implementation. 
* This issue tracker has screenshots of the software setup (router and Node-RED).

The issue tracker -> [issue](https://github.com/cu-ecen-aeld/final-project-GautamaGandhi/issues/14)
