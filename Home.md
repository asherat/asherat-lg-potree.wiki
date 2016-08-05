# LG-Potree - Point Cloud Visualization for Liquid Galaxy
An adaptation of <a href="http://potree.org/">Potree</a> for the Liquid Galaxy. 

This makes use of <a href="https://github.com/EndPointCorp/lg-three">lg-three.js</a>.

## Installation

* Download this repository.  
* Download peruse-a-rue from [Asherat peruse-a-rue](https://github.com/asherat/asherat666-peruse-a-rue)
* Save both repositories at /home/lg.  

Now, you can either run install.sh or follow the next steps:
* Copy nodeServer files inside asherat666-peruse-a-rue.  
* Copy php-interface files inside /var/www.  
* You can use the scripts inside the Scripts folder to start and stop the application.  
* [Get ssh access](How-to-get-SSH-access-to-Liquid-Galaxy)
* [Compile controller drivers](SpaceNavigator-controller-drivers)

## Point Cloud Data
The data has to be converted using [Potree Converter](https://github.com/potree/PotreeConverter/releases).  
The files that Potree Converter accepts are XYZ, LAS, LAZ, PTX or PLY.  
Copy the converted data inside the resources/pointclouds folder. 
 
## Usage (BROWSER):
* Open http://[nodeIP]
* Fill in the IP for the dLG and the IP and Port of the Node Server (Port is 8086 by default)
* Press Initialize LG-Potree

If for some reason you would need to refresh the browsers, click on Refresh Browsers.  

You can access the point cloud viewer manager page by clicking on [Point Cloud Manager](Point-Cloud-Manager).  

You can switch between point cloud data by selecting it from the menu.  

## Usage (SHELL):

Run the Peruse-a-rue NodeJS server by executing asherat666-peruse-a-rue/bin/peruse-a-rue.  
Run the SpaceNavigator
Compile nodeLib/spacenav-emitter.c and run the spacenav-emitter with the  "Device, NodeIP, NodePort" arguments .  
Open Chromium browser with the following URLs.  

    http://[node_IP]:[node_Port]/lg-potree  # master
    http://[node_IP]:[node_Port]/lg-potree/slave.html?yawOffset=1  # one screen right
    http://[node_IP]:[node_Port]/lg-potree/slave.html?yawOffset=-1 # one screen left

Where yawoffset = The x index of the screen, 1 is one screen to the right and -1 is one screen to the left.  

## Controls
### Mouse
* Holding right-click and dragging the mouse changes the camera rotation.  
* Holding left-click and dragging the mouse changes the camera position.  
* The mouse-wheel changes the displacement speed.  

### Keyboard
* A, D (x-axis), W, S (z-axis), R, F (y-axis) changes the camera position (X, Z, Y).  
* T, G (x-axis), Z, C (z-axis), Q, E (y-axis) changes the camera rotation.  
* Press L to reset the camera.

### Spacenavigator 
Move using the sixaxis controller.  
Use left and right buttons to increase or decrease the displacement speed, respectively.  
Use both buttons simultaneously to reset the camera.  

