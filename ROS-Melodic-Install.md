# Install ROS Melodic on Windows

`
mkdir c:\opt\chocolatey
set ChocolateyInstall=c:\opt\chocolatey
choco source add -n=ros-win -s="https://aka.ms/ros/public" --priority=1
choco upgrade ros-melodic-moveit -y --execution-timeout=0
`

# Create MoveIt Workspace

```
:: activate ROS environment
c:\opt\ros\melodic\x64\setup.bat

:: checkout MoveIt tutorial packages
mkdir c:\moveit_ws\src
cd c:\moveit_ws\src

git clone https://github.com/ros-planning/moveit_tutorials.git -b melodic-devel
git clone https://github.com/ros-planning/panda_moveit_config.git -b melodic-devel
git clone https://github.com/frankaemika/franka_ros-release -b release/kinetic/franka_description

:: build packages
cd c:\moveit_ws
catkin_make
```

# Activate Workspace: 

`C:\moveit_ws\devel\setup.bat`