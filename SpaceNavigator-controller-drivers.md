In order to use the SpaceNavigator, place the drivers/90-spacenavigator.rules inside /etc/udev/rules.d folder, so it assigns a name to the input device.  
Then compile the driver file by executing "gcc -m32 -o NODEJSPATH/spacenav-emitter NODEJSPATH/spacenav-emitter.c".  
You might need to install gcc and gcc-multilib.  
## Usage (BROWSER):
* Open http://[nodeIP]/potree 
* Fill in the IP for the external LG and the Port destination of the Node Server #Port is 8086 by default
* Press Initialize LG-Potree

If for some reason you would need to refresh the browsers, click on Refresh Browsers.  

You can access the point cloud viewer manager page by clicking on Point Cloud Manager.  

You can switch between point cloud data by selecting it from the menu.  
