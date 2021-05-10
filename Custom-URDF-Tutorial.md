# How To Make A Custom URDF

## 1. Prepare `catkin` Workspace
`
cd C:\moveit_ws\src
catkin_make
`

## 2. Create Package For URDF
`
catkin_create_pkg package_name
`

## 3. Add The Following To `C:\moveit_ws\src\package_name\package.xml`

Add the following after `<buildtool_depend>catkin</buildtool_depend>`

'''
<buildtool_depend>catkin</buildtool_depend>
<test_depend>roslaunch</test_depend>
<build_export_depend>joint_state_publisher</build_export_depend>
<build_export_depend>robot_state_publisher</build_export_depend>
<build_export_depend>rviz</build_export_depend>
<build_export_depend>xacro</build_export_depend>
<exec_depend>joint_state_publisher</exec_depend>
<exec_depend>robot_state_publisher</exec_depend>
<exec_depend>rviz</exec_depend>
<exec_depend>xacro</exec_depend>
'''

## 4. Create The Following New Folders

```
mkdir C:\moveit_ws\src\package_name\launch
mkdir C:\moveit_ws\src\package_name\rviz
mkdir C:\moveit_ws\src\package_name\urdf
mkdir C:\moveit_ws\src\package_name\meshes
mkdir C:\moveit_ws\src\package_name\meshes\visual
mkdir C:\moveit_ws\src\package_name\meshes\collision
```

## 5. Copy `.stl` files into both the `meshes/visual` and `meshes/collision` folders.

## 6. Create Xacro File

In the `C:\moveit_ws\src\package_name\urdf` folder create a new file called `package_name.xacro` and add the following information:
```
<?xml version="1.0" encoding="utf-8"?>
<robot xmlns:xacro="https://ros.org/wiki/xacro" name="Arm">
  <link name="base_btm">
    <visual>
      <geometry>
        <mesh filename="package://ur5_with_measurement_tool/meshes/visual/ArmBase.stl" />
      </geometry>
      <origin rpy="0 0 0" xyz="0 -.08 0" />
    </visual>
    <collision>
      <geometry>
        <mesh filename="package://ur5_with_measurement_tool/meshes/collision/ArmBase.stl" />
      </geometry>
      <origin rpy="0 0 0" xyz="0 -.08 0" />
    </collision>
  </link>

  <link name="base_tp">
    <visual>
      <geometry>
        <mesh filename="package://ur5_with_measurement_tool/meshes/visual/ArmBaseTop.stl" />
      </geometry>
      <origin rpy="0 0 0" xyz="0 -.08 0" />
    </visual>
    <collision>
      <geometry>
        <mesh filename="package://ur5_with_measurement_tool/meshes/collision/ArmBaseTop.stl" />
      </geometry>
      <origin rpy="0 0 0" xyz="0 -.08 0" />
    </collision>
  </link>

  <link name="link_a">
    <visual>
      <geometry>
        <mesh filename="package://ur5_with_measurement_tool/meshes/visual/LinkA.stl" />
      </geometry>
      <origin rpy="0 0 0" xyz="0 -.08 -.165" />
    </visual>
    <collision>
      <geometry>
        <mesh filename="package://ur5_with_measurement_tool/meshes/collision/LinkA.stl" />
      </geometry>
      <origin rpy="0 0 0" xyz="0 -.08 -.165" />
    </collision>
  </link>

  <link name="link_b">
    <visual>
      <geometry>
        <mesh filename="package://ur5_with_measurement_tool/meshes/visual/LinkB.stl" />
      </geometry>
      <origin rpy="0 0 0" xyz="0 -.08 -.33" />
    </visual>
    <collision>
      <geometry>
        <mesh filename="package://ur5_with_measurement_tool/meshes/collision/LinkB.stl" />
      </geometry>
      <origin rpy="0 0 0" xyz="0 -.08 -.33" />
    </collision>
  </link>

  <link name="end_effector">
    <visual>
      <geometry>
        <mesh filename="package://ur5_with_measurement_tool/meshes/visual/EndEffector.stl" />
      </geometry>
      <origin rpy="0 0 0" xyz="0 -.08 -.495" />
    </visual>
    <collision>
      <geometry>
        <mesh filename="package://ur5_with_measurement_tool/meshes/collision/EndEffector.stl" />
      </geometry>
      <origin rpy="0 0 0" xyz="0 -.08 -.495" />
    </collision>
  </link>

  <joint name="base" type="continuous">
    <parent link="base_btm"/>
    <child link="base_tp"/>
    <axis xyz="0 0 1" />
  </joint>


  <joint name="base_to_link_a" type="revolute">
    <parent link="base_tp"/>
    <child link="link_a"/>
    <limit effort="30" velocity="1.0" lower="-1.5708" upper="1.5708" />
    <axis xyz="0 1 0" />
    <origin rpy="0 0 0" xyz="0 0 .165" />
  </joint>

  <joint name="link_a_to_link_b" type="revolute">
    <parent link="link_a"/>
    <child link="link_b"/>
    <limit effort="30" velocity="1.0" lower="-1.5708" upper="1.5708" />
    <axis xyz="0 1 0" />
    <origin rpy="0 0 0" xyz="0 0 .165" />
  </joint>

  <joint name="link_b_to_end_effector" type="revolute">
    <parent link="link_b"/>
    <child link="end_effector"/>
    <limit effort="30" velocity="1.0" lower="-1.5708" upper="1.5708" />
    <axis xyz="0 1 0" />
    <origin rpy="0 0 0" xyz="0 0 .165" />
  </joint>
</robot>

```