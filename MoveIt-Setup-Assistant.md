## 1. Launch MoveIt Setup Assistant
`roslaunch moveit_setup_assistant setup_assistant.launch`

 - Once the assistant has been launched choose _Create New MoveIt Configuration Package_, then browse to your URDF file located at `C:\moveit_ws\src\package_name\urdf\package_name.urdf`. Finally click _Load Files_, to load your URDF into the assistant.

## 2. Generate Self-Collision Matrix
 - Select _Self-Collision_ tab on the left side of the assistant, and then click _Generate Collision Matrix_.

## 3. Add Virtual Joints
 - Virtual Joints are used to secure your URDF to the world 

![](https://gramaziokohler.github.io/compas_fab/latest/_images/08_ros_create_moveit_package_02.jpg)