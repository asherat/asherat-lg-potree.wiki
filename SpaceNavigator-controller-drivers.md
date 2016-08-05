In order to use the SpaceNavigator, place the drivers/90-spacenavigator.rules inside /etc/udev/rules.d folder, so it assigns a name to the input device. 

(You might need to install gcc and gcc-multilib first)  
Then compile the driver file by executing "gcc -m32 -o asherat666-peruse-a-rue/bin/spacenav-emitter asherat666-lg-potree/drivers/spacenav-emitter.c".  

Make sure that the device is plugged in and execute spacenav-emitter with the following parameters (Device) (nodeIP) (nodePort) (for example "asherat666-peruse-a-rue/bin/spacenav-emitter /dev/input/spacenavigator 127.0.0.1 8086")


