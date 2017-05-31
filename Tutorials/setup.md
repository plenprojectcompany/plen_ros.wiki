
## Install ROS
Please check [this page](http://wiki.ros.org/Documentation) and install ROS to your PC that is installed Ubuntu.

\* The distribution of ROS on PLEN2 is **ROS Indigo Igloo** so that you should choice that when you install ROS.

### Create a Workspace
Please create a working directory to develop with ROS.
After that, initialize the working directory environment as follows:

```bash
$ mkdir -p ~/catkin_ws/src
$ cd ~/catkin_ws/src
$ catkin_init_workspace
$ cd ~/catkin_ws
$ catkin_make
```

There is a setup script to initialize the environment.
Please enter command below.

```bash
$ source ~/catkin_ws/devel/setup.bash
```

This process needs at first time whenever use ROS. Thus, I recommend to add script to **.bashrc** file.

```bash
source /opt/ros/indigo/setup.bash
source ~/catkin_ws/devel/setup.bash
```

### Create a Package
Please change directory and create a package.

```bash
$ cd ~/catkin_ws/src
```

```bash
$ catkin_create_pkg <YOUR_PACKAGE_NAME> rospy roscpp std_msgs
```

And then, run `catkin_make` again.

```bash
$ cd ~/catkin_ws
$ catkin_make
$ source ~/catkin_ws/devel/setup.bash
```

Now, your package can be available.
Please check it with following command:

```bash
catkin_ws$ roscd <YOUR_PACKAGE_NAME>
catkin_ws/src/<YOUR_PACKAGE_NAME>$
```

If you can do it, creating a package is succeeded.

## Setting Up ROS Environment
After connect your PC to PLEN2, please check IP address of your PC with `ifconfig` command.
Then, change ROS environment parameters as follows:

```bash
export ROS_IP=<PC_IP_ADDRESS>
export ROS_HOSTNAME=<PC_IP_ADDRESS>
export ROS_MASTER_URI=http://192.168.42.1:11311
```

Now, your PC can communicate other ROS setuped devices.