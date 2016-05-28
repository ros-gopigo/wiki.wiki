Welcome to the ROS GoPiGo wiki!

To use the ros node for controlling your GoPiGo robot, download and compile the node and the library first. Follow the instructions at https://github.com/ros-gopigo/rosinstall-repo. After your setup and source the workspace, your are ready to run.

To run the gopigo node:
```
roslaunch ropigo ropigo.launch
```

If you receive an error like `Error writing to GoPiGo (errno 9): Bad file descriptor` you may need to install the package `i2c-tools`.
For Debian/Ubuntu:
```
sudo apt install i2c-tools
```

After the i2c tools are installed, you are able to check if the GoPiGo is connected to your Raspberry Pi:
```
sudo i2cdetect -y 1
```
should return:
```
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- 08 -- -- -- -- -- -- -- 
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
```