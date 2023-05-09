When installing this system from the ground up there are some systems that may not install properly when the `rosdep install --from-paths src --ignore-src -r -y --rosdistro humble` is run. Here's a list of additional commands that may need to be installed separately when running the navigation part of the project:

```sudo apt install ros-humble-geographic-msgs
sudo apt install ros-humble-xacro
sudo apt install ros-humble-twist-mux
sudo apt install ros-humble-robot-localization
```