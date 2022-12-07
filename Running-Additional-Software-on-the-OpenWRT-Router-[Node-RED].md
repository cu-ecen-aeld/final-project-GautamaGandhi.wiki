Since the OpenWRT Router is a Linux machine, we can run additional software which can be integrated into the project. 

## What is Management Port 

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

## Management Interface with TCP Socket 
![management_port](https://user-images.githubusercontent.com/18268460/205520316-4a42a2cc-fdb4-47f9-856a-4d06e95a9fba.jpg)
* Node-RED is an event-driven programming interface, the programming is done using GUI elements which represent blocks of code and different blocks of code can be connected together to achieve the required functionality. 
* In our setup, we have a UI with control elements to manage the demo and features. This control/management data is sent over to the client and server over TCP sockets. The client and server implement a secondary management socket on a different thread to receive these messages and act on the main thread which is running the demo. The above diagram shows the implementation. 
* This issue tracker has screenshots of the software setup (router and Node-RED).

The issue tracker -> [issue](https://github.com/cu-ecen-aeld/final-project-GautamaGandhi/issues/14)