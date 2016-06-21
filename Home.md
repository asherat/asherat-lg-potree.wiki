# LG-Potree - Cloud Point Visualization for Liquid Galaxy

An adaptation of <a href="http://potree.org/">Potree</a> for the Liquid Galaxy. 

Download this repository into <a href="https://github.com/EndPointCorp/lg-peruse-a-rue/">peruse-a-rue's node.js server</a>'s public directory. 



This makes use of <a href="https://github.com/EndPointCorp/lg-three">lg-three.js</a>.

##### Potree Display

Arguments to display:

- yawoffset : The x index of the screen, 1.0 is one screen to the right.

Usage:

    http://lg1:8086/examples/main.html  # master
    http://lg1:8086/examples/slave.html?yawoffset=1  # one screen right
    http://lg1:8086/examples/slave.html?yawoffset=-1 # one screen left

##### Mouse
Holding right-click and dragging the mouse changes the camera rotation.  
Holding left-click and dragging the mouse changes the camera position.  
The mouse-wheel changes the displacement speed.  

##### Keyboard
A, S, W, D, R, F changes the camera position.  
Q, E, Z, C, changes the camera rotation.  

##### Spacenavigator
Use Spacenavigator with nodeLib/spacenav-emitter and replace the multiaxis.js inside the NodeJS server's lib directory with nodeLib/multiaxis.js.  
Use both buttons simultaneously to reset the camera position.