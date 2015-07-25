---------------
Setup Workspace
---------------
**Note the directory doesn't need be as following it can something like ~/se306/ros_lab1/se306_example/etc  
`source ~/indigo_workspace/setup.bash`  
add the above line to the file located ~/.bashrc  
  
To check if it's correctly set up, use the command:  
`echo $ROS_PACKAGE_PATH`  
Your se306_example folder should be on the package path.  
If it does not include your workspace directory do:  
`export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:[full_path_to_your_workspace]`   
can add the above line to ~/.bashrc if the package path keeps getting reset  

-------
Running
-------

-roscreate-pkg need to be run at right dir eg roscd  
-roscore -can be run anywhere?   
-rosrun also need to be at right dir eg roscd (for stage)  
-rosrun for robot (eg rosrun se306example R0) can be run anywhere (probably due to adding the dir to env variable)  

NOTE these are added to se306example/CMakeList.txt  
```
rosbuild_add_executable(R0 src/R0.cpp)
rosbuild_add_executable(R1 src/R1.cpp)
```  

rosmake need to be run from se306example  
-If the rosmake (which should be done in the package directory) doesn't work, check the environment variable **$ROS_PACKAGE_PATH**. If it does not include your workspace directory do:  
`export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:[full_path_to_your_workspace]`   
add the above line to ~/.bashrc if the package path keeps getting reset  
-use following if dependency problem  
`rosdep update`   