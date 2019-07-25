# What is this?
* This is a guide for setting up ROS-based control of the Kinova arm (j2s7s300 in this case) from a blank Ubuntu installation

# What are those boxes?
* The grey boxes represent terminal commands.
* To run terminal a terminal command, open a terminal ([ctr] + [alt] + [t]), type or paste the command, and press [enter]
    * One line at a time is suggested in case any errors occur

# Set-Up
1. [Install ROS melodic on Ubuntu](https://wiki.ros.org/melodic/Installation/Ubuntu) (simplified commands below)
```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
sudo apt update
sudo apt install ros-melodic-desktop-full
sudo rosdep init
rosdep update
echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

2. Set up your catkin workspace
```bash
cd ~
mkdir catkin_ws
cd catkin_ws
mkdir src
catkin_make
echo "source $HOME/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

3. Download required ROS packages
```bash
sudo apt install ros-melodic-moveit
sudo apt install ros-melodic-trac-ik
```

4.  Download and compile my version of the Kinova package for Ubuntu
```bash
sudo apt install git
cd ~/catkin_ws/src
git clone https://github.com/alecGraves/kinova-ros
cd ..
catkin_make
```

5. Allow USB connections from ROS:
```bash
cd ~/catkin_ws/src/kinova-ros
sudo cp kinova_driver/udev/10-kinova-arm.rules /etc/udev/rules.d/
sudo reboot # this restarts your computer
```

# Running MoveIt!

1. Run the driver
```bash
roslaunch kinova_bringup kinova_robot.launch kinova_robotType:=j2s7s300
```
* If the program crashes, check the robot is powered on, check the usb connection.
* Unplug and restart the robot arm if the above step does not work.


2. Launch the kinova moveit gui demo in a new terminal
```bash
roslaunch j2s7s300_moveit_config j2s7s300_demo.launch
```
### Manual Control
1. Move the robot
    1. maximize the RVIZ window
    2. drag the target arrow to a new position
    3. select the planning tab on the bottom left
    4. click plan and execute to move the arm to the new target

### Programatic (Python) Control
This is trickier, but [this tutorial](https://docs.ros.org/kinetic/api/moveit_tutorials/html/doc/move_group_python_interface/move_group_python_interface_tutorial.html) should provide enough information to make a simple movement program.

There are some tricks you can learn to do to account for moveit! planning and motion failures, but that is beyond the scope of this introductory set-up page.

Good luck!