#Installation
1. Setup a catkin work space setup. Following this [tutorial](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)
2. Change into source directory `cd ~/catkin_ws/src`
3. Clone the git repo: `git clone https://github.com/RedSquirrelLabs/eddiebot.git`
4. Ensure that the ROS_PACKAGE_PATH includes: /home/USERNAME/catkin_ws/src/:/opt/ros/groovy/share/:/opt/ros/groovy/stacks/
5. If you need to modify the path: `export  ROS_PACKAGE_PATH=/home/USERNAME/catkin_ws/src/:/opt/ros/groovy/share/:/opt/ros/groovy/stacks/`
6. Install dependencies: 
   * Install KDL `rosdep install kdl`
   * Make KDL `rosmake kdl`
   * Change into source directory `cd ~/catkin_ws/src`
   * Clone App Manager `git clone https://github.com/pr2/app_manager.git`
   * Install App Manager `sudo easy_install app_manager`
   * Install Joystick Drivers `sudo apt-get install ros-groovy-joystick-drivers`
   * Install Openni Camera `sudo apt-get install ros-groovy-openni-camera`
   * Install Openni Camera Launch `sudo apt-get install ros-groovy-openni-launch`
   * Eddibot Dependencies Install `rosdep install eddiebot`
   * Eddiebot Install 'rosmake eddiebot'
7. At this point, you should plug in the Eddiebot USBs into your machine if you have yet to do so. Plugging in the main board will result in the board showing as /dev/ttyUSB. 
   * Ensure the permissions on the device are modified `sudo chmod 666 /dev/ttyUSB0`

#Running Eddiebot
1. Now from the catkin work space, you should be able to launch Eddiebot. 
  * Execute: 

#Controlling Eddiebot via Joystick
If you have the full set of hardware, including a XBox controller as well as the Microsoft XBox receiver installed and plugged in, you can start by launching the Eddiebot services and controlling the robot via XBox controller.
1. An additional set of git libraries are required
   * Change directories into the catkin source `cd ~/catkin_ws/src`
   * Clone the git repository `git clone https://github.com/robotictang/eddiebot_teleop.git`
