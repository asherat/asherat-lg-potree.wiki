# LG-Potree - Point Cloud Visualization for Liquid Galaxy

An adaptation of <a href="http://potree.org/">Potree</a> for the Liquid Galaxy. 

This makes use of <a href="https://github.com/EndPointCorp/lg-three">lg-three.js</a>.

## Installation

Download this repository and copy the nodeServer folder into peruse-a-rue's NodeJS server's directory.  
You can use one of the following:
* [Asherat peruse-a-rue](https://github.com/asherat/asherat666-peruse-a-rue)
* [Endpoint peruse-a-rue](https://github.com/EndPointCorp/lg-peruse-a-rue/)

Copy php-interface files inside /var/www/potree

#### SSH_KEYS

In order to enable the browser to send ssh commands by PHP, follow these steps:
* ssh-keygen (DON'T use a passphrase, as there is a known bug that it won't allow access)
* mkdir /opt/www-files
* cp $HOME/.ssh/id-rsa* /opt/www-files
* chown www-data:www-data /opt/www-files
* chown www-data:www-data /opt/www-files/*

## Usage (BROWSER):
* Open http://nodeIP/potree 
* Fill in the IP for the external LG and the Port destination of the Node Server #Port is 8086 by default
* Press Initialize LG-Potree

If for some reason you would need to refresh the browsers, click on Refresh Browsers.  

You can access the point cloud viewer manager page by clicking on Point Cloud Manager.  

You can switch between point cloud data by selecting it from the menu.  

## Usage (SHELL):

Run the Peruse-a-rue NodeJS server.  
Compile nodeLib/spacenav-emitter.c and run it with the arguments "Device, NodeIP, NodePort".  
Open Chromium browser with the following URLs.  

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

## Point Cloud Data
The data has to be converted using [Potree Converter](https://github.com/potree/PotreeConverter/releases).  
The source files that Potree Converter accepts are XYZ, LAS, LAZ, PTX or PLY.  
Include the converted data inside the resources/pointclouds folder.