# Intro
The Autonomous Vessel Vision System (AVVS) is designed to take a pre-existing oceanic research vessel owned by the Oregon State University College of Earth, Ocean, and Atmospheric Sciences and make it autonomous. The vessel is for studying the interactions of salt-fresh water interfaces, often in areas with irregular magnetic fields making standard radio control systems difficult to operate. So the AVVS needs to be able to identify and navigate around glaciers, other boats, and contend with currents and winds without constant communication with the researchers overseeing it. The goal of this system is to have full pathfinding and navigation based on environmental input. 

#Installation and Operation
Currently this system is split between 2 branches, LIDAR and Robolocalization. These branches are intended to be fully integrated together further into the development process. The two branches have slightly different running instructions but near identicalinstallation instructions at the moment that are listed below. 

## General Installation of the systems

NOTE: If you use a different shell (csh, ect) replace `.bash` with the file extentsion for your given shell.

1. Use the ROS2 docs to [Install ROS2 Humble](https://docs.ros.org/en/humble/Installation.html) (LINUX STRONGLY RECOMMENDED).
 * NOTE: you might need to init rosdep before installing the dependencies, which can also be found in the ROS2 Humble docs

2. Clone the desired branch from this repo
)
3. Install dependencies from the head directory of the project (capstone_boat_23 by default):
   * `rosdep install --from-path src`

 * If that gives you issues try:
   * `rosdep install --from-paths src --ignore-src -r -y --rosdistro humble`

3. Building
   *Run the following commands to build the project, be su
    * `source /opt/ros/humble/local_setup.bash`

    * `colcon build`

    * `source install/setup.bash`

## Running the LIDAR branch

 * Run these two commands in two seperate terminals or :

   * `ros2 launch multiple_object_tracking_lidar multiple_object_tracking_lidar.launch.py`
      * This terminal will be outputting a datastream of what information the  LIDAR system is seeing that can be used for navigation once integrated.

   * `ros2 run lidar_faker faker`
      * This Terminal will output tuples of test data that is in the same format that the LIDAR sensor does. In real world and simulation testing this program will be replaced by sensors or simulation of sensors that is accurate to the environment the system is navigating


## Running the Robolocalization branch
* Now to start sim and nav2 simply run:
	ros2 launch articubot_one launch_sim.launch.py world:=./src/articubot_one/worlds/obstacles.world
nav2 will start about 3 seconds after the sim starts

* To run gps waypoint follower, change to the directory `capstone_boat_23/src/articubot_one/launch` and use this command: 
```python3 gpswaypointfollower.py ../config/gpswaypoints.yaml```

**Needs to be added:** Information on how to open RVIZ2 and Gazebo should look to the user when running the program