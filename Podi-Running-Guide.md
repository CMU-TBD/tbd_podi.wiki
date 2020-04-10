Make sure you have setup all the software dependencies and settings. Refer to the [setup guide](https://github.com/CMU-TBD/tbd_podi/wiki/Podi-Setup-Guide).

## Physical Setup:
1. The serial usb connector (blue) is plugged in.
1. Handle ftdi usb connector is plugged in.
1. Make sure the LIDAR's ethernet cable is plugged in. (Only required when laser is running)
1. Make sure ZED is connected to one of the USB3.0 ports.

## Launch files:
We utilize a hierarchical structure to Podi's launch file, each file depends on each other. All launches files are in the package [tbd_podi_common](https://github.com/CMU-TBD/tbd_podi/blob/master/tbd_podi_common)
* [`control_robot_base.launch`](https://github.com/CMU-TBD/tbd_podi/blob/master/tbd_podi_common/launch/control_robot_base.launch) This is the base launch file, it starts the robot, publishes the state of the robot's handle, publishes the robot model and state on the `robot_description` topic, and  enable joystick control of the robot. 
* [`control_robot_laser.launch`](https://github.com/CMU-TBD/tbd_podi/blob/master/tbd_podi_common/launch/control_robot_laser.launch). Includes `control_robot_base.launch` but also starts the LiDAR.
* [`control_robot_laser_and_ZED.launch`](https://github.com/CMU-TBD/tbd_podi/blob/master/tbd_podi_common/launch/control_robot_laser_and_ZED.launch): Includes `control_robot_laser.launch` but also starts a ZED node.
