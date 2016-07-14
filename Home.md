# LG-Potree - Cloud Point Visualization for Liquid Galaxy

An adaptation of <a href="http://potree.org/">Potree</a> for the Liquid Galaxy. 

This makes use of <a href="https://github.com/EndPointCorp/lg-three">lg-three.js</a>.

## Installation

Download this repository and copy lg-potree folder into peruse-a-rue's NodeJS server's public directory.  
You can use one of the following:
* [Asherat peruse-a-rue](https://github.com/asherat/asherat666-peruse-a-rue)
* [Endpoint peruse-a-rue](https://github.com/EndPointCorp/lg-peruse-a-rue/)

Copy nodeLib/multiaxis.js inside the NodeJS server's lib directory (overwrite)

Copy php-interface files inside /var/www/potree

Copy the scripts files inside /home/lg/bin (if you have a different location, please modify the php-interface files as needed)

### Usage (BROWSER):
* Open http://lg1:81/potree
* Fill in the IP and Port destination of the Node Server
* Press Initialize LG-Potree
* Press Connect SpaceNavigator

If for some reason you would need to refresh the browsers, click on Refresh Browsers.  

You can access the cloud point viewer manager page by clicking on Cloud Point Manager.  

You can switch between cloud point data by selecting it from the menu (NOT IMPLEMENTED YET).  

### Usage (SHELL):

Run the Peruse-a-rue NodeJS server.  
Compile nodeLib/spacenav-emitter.c and run it with the arguments "Device, NodeIP, NodePort".  
Open Chromium browser with the fullowing URLs.  

    http://lg1:8086/potree  # master
    http://lg1:8086/potree/slave.html?yawOffset=1  # one screen right
    http://lg1:8086/potree/slave.html?yawOffset=-1 # one screen left

Where yawoffset = The x index of the screen, 1 is one screen to the right and -1 is one screen to the left.  

## Controls
### Mouse
Holding right-click and dragging the mouse changes the camera rotation.  
Holding left-click and dragging the mouse changes the camera position.  
The mouse-wheel changes the displacement speed.  

### Keyboard
A, D, W, S, R, F changes the camera position (X, Z, Y).  
T, G, Z, C, Q, E changes the camera rotation (RX, RZ, RY).  

### Spacenavigator
Use Spacenavigator with nodeLib/spacenav-emitter and replace the multiaxis.js inside the NodeJS server's lib directory with nodeLib/multiaxis.js.  
Use both buttons simultaneously to reset the camera position.

## Cloud Point Data
The data has to be converted using [Potree Converter](https://github.com/potree/PotreeConverter/releases).  
The source files that Potree Converter accepts are XYZ, LAS, LAZ, PTX or PLY.  
Include the converted data inside the resources/pointclouds folder and link the master.html and slave.html path parameter to it.