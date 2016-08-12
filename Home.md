# Point Cloud Visualization for Liquid Galaxy
An adaptation of <a href="http://potree.org/">Potree</a> for the Liquid Galaxy. 

This makes use of <a href="https://github.com/EndPointCorp/lg-three">lg-three.js</a>.

## Requeriments
Have an apache2 server with php5 and libssh2-php libraries.  
```
sudo apt-get install apache2 php5 libssh2-php && sudo service apache2 restart  
```
Have chromium-browser installed with WebGL enabled in the Liquid Galaxy nodes.  
In order to check and/or active WebGL, follow this [LINK](http://askubuntu.com/questions/299345/how-to-enable-webgl-in-chrome-on-ubuntu)

## Installation
Get the necessary dependencies (gcc-multilib is used to compile the SpaceNavigator drivers)

    sudo apt-get install git nodejs npm ssh gcc-multilib

Get the latest repository versions

    cd /home/lg
    git clone https://github.com/asherat/asherat666-lg-potree
    git clone https://github.com/asherat/asherat666-peruse-a-rue

Copy this repository files into peruse-a-rue  

    cp /home/lg/asherat666-lg-potree/scripts/* /home/lg/asherat666-peruse-a-rue
    cp -R /home/lg/asherat666-lg-potree/nodeServer/* /home/lg/asherat666-peruse-a-rue

Copy the php-interface into apache2 server

    sudo cp /home/lg/asherat666-lg-potree/php-interface/html/* /var/www/html

Install nodejs libraries

    cd /home/lg/asherat666-peruse-a-rue
    npm install express express-fileupload unzip

[Get ssh access](How-to-get-SSH-access-to-Liquid-Galaxy)

[Compile controller drivers](SpaceNavigator-controller-drivers)

Allow access to the Server

    sudo iptables -I INPUT -p tcp --dport [PORT] -j ACCEPT  # Port by default is 8086
    sudo iptables-save
    sudo reboot

## Initialization (BROWSER):
* Open http://[node_IP]
* Fill in the IP of the Liquid Galaxy
* Fill in the IP and Port of the Node Server (Port is 8086 by default)
* Press Initialize LG-Potree

If for some reason you would need to refresh the browsers, click on Refresh Browsers.  

You can access the point cloud manager page by clicking on [Point Cloud Manager](Point-Cloud-Manager).  

You can access the point cloud library page to change the current visualized Point Cloud Data.  

## Initialization (SHELL):

You can use the scripts inside the Scripts folder to start and stop the application or by following the next steps:

* Run the Peruse-a-rue NodeJS server by executing asherat666-peruse-a-rue/bin/peruse-a-rue.  
* Run the SpaceNavigator
* Make sure that the device is plugged in and execute 
```
    spacenav-emitter [Device] [NodeIP] [NodePort]
```  
For example 
```
    bin/spacenav-emitter /dev/input/spacenavigator 127.0.0.1 8086
```
* Open Chromium browsers with the following URLs in the Liquid Galaxy nodes:  
```
    http://[node_IP]:[node_Port]/lg-potree  # master  
    http://[node_IP]:[node_Port]/lg-potree/slave.html?yawOffset=1  # one screen right  
    http://[node_IP]:[node_Port]/lg-potree/slave.html?yawOffset=-1 # one screen left  
```
   Where yawoffset = The x index of the screen, 1 is one screen to the right and -1 is one screen to the left.  

* Open the Point Cloud Library by entering the following URL:

    http://[node_IP]:[node_Port]/lg-potree/library # Kiosk

* You can access the Point Cloud Manager by going the the following URL:

    http://[node_IP]:[node_Port]/lg-potree/manager

## Usage
### Point Cloud Library
In the library you can switch between point cloud data by selecting it from the menu.  

It also has a menu at the top-right corner that changes the different options from Potree in the Liquid Galaxy.
Just change the manager options as you would usually do in the master node.  

You can press the Refresh browsers to tell the Liquid Galaxy browsers to refresh (through javascript).  

### Point Cloud Manager
This page allows you to manage the different Point Clouds to be visualized.  
If you would like to add/edit/remove point cloud data, please refer to [Adding, editing or removing Point Cloud data](Adding,-editing-or-removing-Point-Cloud-data).  


## Controls
### Mouse
* Holding right-click and dragging the mouse changes the camera rotation.  
* Holding left-click and dragging the mouse changes the camera position.  
* The mouse-wheel changes the displacement speed.  

### Keyboard
* A, D (x-axis), W, S (z-axis), R, F (y-axis) changes the camera position.  
* T, G (x-axis), Z, C (z-axis), Q, E (y-axis) changes the camera rotation.  
* Use the wheel to increase or decrease the displacement speed.
* Press L to reset the camera.

### Spacenavigator 
Move using the sixaxis controller.  
Use the right and left buttons to increase or decrease the displacement speed, respectively.  
Use both buttons simultaneously to reset the camera.  

