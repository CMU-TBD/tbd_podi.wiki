This is the guide for Ubuntu 20.04 and ROS Noetic.

## Setup:
1. Install ROS Noetic with the `desktop-full` setting. You can follow the [instructions here](http://wiki.ros.org/noetic/Installation/Ubuntu).
1. Install the packages we need to build and run.
   ```Bash
   sudo apt install python3-vcstool python3-pygame python3-osrf-pycommon python3-catkin-tools
   ```
1. Create a new ROS workspace and import all the ROS packages
   ```Bash
   mkdir -p sim_ws/src & cd sim_ws/src
   wget https://raw.githubusercontent.com/CMU-TBD/tbd_podi/master/install.repos
   vcs import < install.repos
   ```
1. Install all dependencies through rosdep
   ```Bash
   sudo apt install python3-rosdep
   sudo rosdep init
   rosdep update
   rosdep install --from-paths . --ignore-src -r
   ```
1. Install python libraries.
   ```Bash
   pip3 install alloylib empy catkin_pkg pyyaml rospkg pygame opencv-python
   ```
1. Now go back to the workspace's root directory and build the packages.
   ```Bash
   catkin build 
   ```
1. Everything should build correctly!

## Test Running the simulator.
1. Navigate to the ROS workspace and source the workspace directory `source devel/setup.bash`
1. Start gazebo with `roslaunch tbd_podi_gazebo spawn_world.launch`
1. You should see gazebo starting up and the GUI interface.
1. Start all the modules and our custom modules with `roslaunch tbd_podi_gazebo modules.launch launch_rviz:=true`
1. To run with ROS Navigation, run
1. Now you can try it with ROS Navigation! 
    1. Run `roslaunch tbd_podi_gazebo start_ros_nav.launch launch_rviz:=true`
    1. You should see RViz loaded with the map.
    1. Select the `2D Nav Goal` on the top bar and pick any white location for the robot to drive to. The robot should now automatically navigate to that location.

Addendum: if this doesn't work, try launching ROS Navigation before starting the modules up:
1. Run `roslaunch tbd_podi_gazebo start_ros_nav.launch launch_rviz:=true`
1. Run `roslaunch tbd_podi_gazebo modules.launch`