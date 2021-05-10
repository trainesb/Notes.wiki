## 1. Launch MoveIt Setup Assistant
`roslaunch moveit_setup_assistant setup_assistant.launch`

 - Once the assistant has been launched choose _Create New MoveIt Configuration Package_, then browse to your URDF file located at `C:\moveit_ws\src\package_name\urdf\package_name.urdf`. Finally click _Load Files_, to load your URDF into the assistant.

## 2. Generate Self-Collision Matrix
 - Select _Self-Collision_ tab on the left side of the assistant, and then click _Generate Collision Matrix_.
![](https://gramaziokohler.github.io/compas_fab/latest/_images/08_ros_create_moveit_package_01.jpg)

## 3. Add Virtual Joints
 - Virtual Joints are used to secure your URDF to the world 
 - Select _Virtual Joints_ tab and click _Add Virtual Joint_
   - Set the Name to `virtual_joint`
   - Set child link and parent name to `world`
   - Lastly set Joint Type to `fixed` then click _Save_
![](https://gramaziokohler.github.io/compas_fab/latest/_images/08_ros_create_moveit_package_02.jpg)

## 4. Add Planning Groups
- Planning Groups are used to define different parts of the robot, like the arm or end-effector, and is later used for the path-planning and motion-planning.
- Select _Planning Groups_ then click _Add Group_

  ### Add The Arm Group
  - Enter group name as `manipulator`
  - For the kinematics solver choose `ur_kinematics/UR5KinematicsPlugin`
  - Let everything else stay the same
![](https://gramaziokohler.github.io/compas_fab/latest/_images/08_ros_create_moveit_package_04.jpg)
  - Click _Add Kin. Chain_ then _Expand All_
![](https://gramaziokohler.github.io/compas_fab/latest/_images/08_ros_create_moveit_package_05.jpg)
  - For _Base Link_ select `base_link`, and for _Tip Link_ select `end-effector`
  - Select `Save`

  ### Add The Gripper Group
  - Enter group name as `gripper`
  - Let everything else stay the same
  - Click _Add Links_
  - Choose `end-effector` and `end-effector_link`, then select the _>_ arrow to add them
  - Select `Save`
![](https://gramaziokohler.github.io/compas_fab/latest/_images/08_ros_create_moveit_package_06.jpg)