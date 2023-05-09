## Missed dependencies: 
When installing this system from the ground up there are some systems that may not install properly when the `rosdep install --from-paths src --ignore-src -r -y --rosdistro humble` is run. Here's a list of additional commands that may need to be installed separately when running the navigation part of the project:

```
sudo apt install ros-humble-geographic-msgs
sudo apt install ros-humble-xacro
sudo apt install ros-humble-twist-mux
sudo apt install ros-humble-robot-localization
```

## Cmake error
Cmake may be unable to find a target when trying to build the system. In the file '/src/articubot_one/CMakeLists.txt' try modifiying the install PROGRAMS instruction to target `${PROJECT_NAME}`. This makes the system target the specific project you are working on and not any of the default locations set by ROS2.
Example of what the full block looks like:
```
install(PROGRAMS
  launch/gpswaypointfollower.py
  launch/robot_navigator.py
  DESTINATION share/${PROJECT_NAME}
)
```