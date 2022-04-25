This is a setup guide on configuring and installing packages for running Podi. By default, the computer on Podi should already configured to do all of these, but if you are using a new account or computer, these steps are needed.

## Required ROS Packages
* ROSARIA: follow the instructions [here](http://wiki.ros.org/ROSARIA/Tutorials/How%20to%20use%20ROSARIA) to download the necessary packages and files. As the company is defunct, you need to download the ARIA source code from [other sources](https://github.com/reedhedges/AriaCoda). The code still works as of Ubuntu 20.04 (Worked with 18.04, 16.04).
    * First build the program with `make` and then install it to system path with `sudo make install`.
* Joy: This is the joystick component. You can install it by running `apt install ros-<distro>-joy`.


## Steps:
1. Add yourself to the group `dialout` and restart your session with this command:`sudo usermod -a -G dialout <USERNAME>`. The computer communicates with Podi through serial connections, the default account doesn't have write access on serial ports. You can gain access by adding yourself to the group `dialout`.
1. Configuring the laser:
   * Podi is attached to a Sick LMS111 Laser. There are a few additional steps to configure a computer with Podi:
       * Open `/usr/local/Aria/params/p3dx-sh.p`. Find the first instance of `LaserType` (under `Section Laser parameters`, might be around line 147) and change it to `lms1xx`. Below it, change `LaserPortType` to `tcp`, and `LaserPort` to `192.168.111.113` (a sticker with this IP address should be taped to the front of the lidar on Podi).
         * Configure a new wired network connection, called something like `Podi Laser Rangefinder`. Click on the `IPv4` tab. Set `IPv4 Method` to `Manual`. Under `Addresses`, fill our one row with the following values:
           * Address: `192.168.111.111`
           * Netmask: `255.255.255.255`
           * Gateway: `192.168.111.113`
        * If the laser capture Podi's body, you can also configure the detection range in this file.
        * Podi's laser rangefinder should now be working! More info can be found at the following links:
           * http://robots.mobilerobots.com/wiki/How_ARIA_Connects_To_Lasers
           * http://robots.mobilerobots.com/wiki/ARIA_and_ARNL_Robot_Parameters
1. Clone this repo and its custom dependencies to your ROS workspace.
   ```
   git clone git@github.com:CMU-TBD/TBD_podi.git
   ```
1. Build the ROS workspace.

Next step is to run the programs, please refer to this [guide](https://github.com/CMU-TBD/tbd_podi/wiki/Podi-Running-Guide).

## Troubleshooting:
* If you want to check just the Aria component without all the ROS machinery, you can run you Aria drivers by running `cd /use/local/Aria/examples` and `./demo -robotPort "/dev/ttyUSB0"`. 
