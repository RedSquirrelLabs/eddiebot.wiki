#Installation
1. Setup a catkin work space setup. Following this [tutorial](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)
2. Change into source directory `cd ~/catkin_ws/src`
3. Clone the git repo: `git clone https://github.com/RedSquirrelLabs/eddiebot.git`
4. Ensure that the ROS_PACKAGE_PATH includes: /home/USERNAME/catkin_ws/src/:/opt/ros/groovy/share/:/opt/ros/groovy/stacks/
5. If you need to modify the path: `export ROS_PACKAGE_PATH=/home/USERNAME/catkin_ws/src/:/opt/ros/groovy/share/:/opt/ros/groovy/stacks/`
6. Install dependencies: 
   * Install KDL `rosdep install kdl`
   * Make KDL 'rosmake kdl'
   * Change into source directory `cd ~/catkin_ws/src`
   * Clone App Manager `git clone https://github.com/pr2/app_manager.git`
   * Install App Manager `sudo easy_install app_manager`
   * Install Joystick Drivers `sudo apt-get install ros-groovy-joystick-drivers`
   * Install Openni Camera `sudo apt-get install ros-groovy-openni-camera`
   * Install Openni Camera Launch `sudo apt-get install ros-groovy-openni-launch`
   * Complete Eddibot Install `rosdep install eddiebot`ou 
7. At this point, you should plug in the Eddiebot USBs into your machine if you have yet to do so. Plugging in the main board will result in the board showing as /dev/ttyUSB. Ensure the permissions on the device are modified:
   * `sudo chmod 666 /dev/ttyUSB0`



5. Execute: rosmake eddiebot
6. 1. kd 1.rosdep install kdl

rosmake kdl
app_manager
git clone https://github.com/pr2/app_manager.git
sudo easy_install app_manager
joy
sudo apt-get install ros-groovy-joystick-drivers
openni_camera: http://wiki.ros.org/openni_camera
sudo apt-get install ros-groovy-openni-camera
sudo apt-get install ros-groovy-openni-launch
Complete eddibot install rosdep install eddiebot
sudo chmod 666 /dev/ttyUSB0

Dependencies: 1. kdl 1.rosdep install kdl
