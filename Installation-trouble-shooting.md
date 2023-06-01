# Shell info:
The below examples use .bash, but if you are using another shell the instructions are the same, but your filepaths will end with .csh or .ect instead.

# Missed dependencies: 
When installing this system from the ground up there are some systems that may not install properly when the `rosdep install --from-paths src --ignore-src -r -y --rosdistro humble` is run. Here's a list of additional commands that may need to be installed separately when running the navigation part of the project:

```
sudo apt install ros-humble-[missing dependency] 

Example:
sudo apt install ros-humble-xacro
```

Rosdep may also attempt and fail to install some python packages, such as Opencv, if this happens use `pip` to install these dependence separately.

# Cmake error:
Cmake may be unable to find a target when trying to build the system. In the file `capstone_boat_23/src/articubot_one/CMakeLists.txt` try modifying the install PROGRAMS instruction from `bin` to `${PROJECT_NAME}`. This makes the system target the specific project you are working on and not any of the default locations set by ROS2.
Example of what the full block looks like:
```
install(PROGRAMS
  launch/gpswaypointfollower.py
  launch/robot_navigator.py
  DESTINATION share/${PROJECT_NAME}
)
```

# Terminal de-sync:

At times the multiple terminals will be unable to communicate with each other. This issue is likely caused by the environment variables of the multiple terminals not being synced with each other. Run the below commands with the same `ROS_DOMAIN_ID` number. 
```
echo "export ROS_DOMAIN_ID=111" >> ~/.bashrc
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc~
printenv | grep -i ROS
```
If the outputs on both terminals is identical after the `printenv` command then the two windows should be communicating with each other normally.

[comment]: <> ( Commenting this out because its not relivant to the current versions, but could be useful later)
[comment]: <> (# Source install error:)
[comment]: <> (Certain parts of this program uses auto generated filepaths, which can sometimes do not get properly mapped.)

[comment]: <> (If running source commands return errors, check the `src/install.bash` file for the correct filepath. 
The `COLCON_CURRENT_PREFIX` should be targeting your `capstone_boat_23/src/install/local_setup.bash`.)
