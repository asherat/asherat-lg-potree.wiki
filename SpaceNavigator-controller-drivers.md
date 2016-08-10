In order to use the SpaceNavigator, copy the udev rule for the spacenavigator, so it assigns a name to the input device in /dev/input. 

    sudo cp /home/lg/asherat666-lg-potree/nodeServer/drivers/90-spacenavigator.rules /etc/udev/rules.d


You can either use the compiled bin/spacenavigator driver or compile it yourself (You might need to install gcc and gcc-multilib first)  

    sudo apt-get install gcc gcc-multilib
    gcc -m32 /home/lg/asherat666-lg-potree/drivers/nodeServer/spacenav-emitter.c -o /home/lg/asherat666-peruse-a-rue/bin/spacenav-emitter

Make sure that the device is plugged in and execute 

    spacenav-emitter [Device] [NodeIP] [NodePort]

For example 

    bin/spacenav-emitter /dev/input/spacenavigator 127.0.0.1 8086

For additional information please refer to this wiki page [LinuxSpaceNavigator](https://github.com/LiquidGalaxy/liquid-galaxy/wiki/LinuxSpaceNavigator)

