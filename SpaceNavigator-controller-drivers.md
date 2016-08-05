In order to use the SpaceNavigator, place the drivers/90-spacenavigator.rules inside /etc/udev/rules.d folder, so it assigns a name to the input device. 
You might need to install gcc and gcc-multilib first.   
Then compile the driver file by executing "gcc -m32 -o asherat666-lg-potree/bin/spacenav-emitter asherat666-lg-potree/drivers/spacenav-emitter.c".  


