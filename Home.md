# LG-Potree - Cloud Point Visualization for Liquid Galaxy

An adaptation of <a href="http://potree.org/">Potree</a> for the Liquid Galaxy. 

This makes use of <a href="https://github.com/EndPointCorp/lg-three">lg-three.js</a>.

## Installation

Download this repository into peruse-a-rue's NodeJS server's public directory.  
You can use one of the following:
* [Asherat peruse-a-rue](https://github.com/asherat/asherat666-peruse-a-rue)
* [Endpoint peruse-a-rue](https://github.com/EndPointCorp/lg-peruse-a-rue/)

Copy nodeLib/multiaxis.js inside the NodeJS server's lib directory (overwrite)


### Usage:

Run the Peruse-a-rue NodeJS server.  
Compile nodeLib/spacenav-emitter.c and run it with the arguments "Device, NodeIP, NodePort".  
Open Chromium browser with the fullowing URLs.  

    http://lg1:8086/examples/main.html  # master
    http://lg1:8086/examples/slave.html?yawOffset=1  # one screen right
    http://lg1:8086/examples/slave.html?yawOffset=-1 # one screen left

Where yawoffset = The x index of the screen, 1 is one screen to the right and -1 is one screen to the left.  

## Controls
### Mouse
Holding right-click and dragging the mouse changes the camera rotation.  
Holding left-click and dragging the mouse changes the camera position.  
The mouse-wheel changes the displacement speed.  

### Keyboard
A, S, W, D, R, F changes the camera position.  
Q, E, Z, C, changes the camera rotation.  

### Spacenavigator
Use Spacenavigator with nodeLib/spacenav-emitter and replace the multiaxis.js inside the NodeJS server's lib directory with nodeLib/multiaxis.js.  
Use both buttons simultaneously to reset the camera position.