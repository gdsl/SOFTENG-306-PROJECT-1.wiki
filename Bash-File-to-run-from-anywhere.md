Here are 3 bash files to run  ROS simulation provide you have gotten it to work at least once before and your file names are as the as the wiki instruction (if not you can change it to match your directories.

These files are run by bash name.sh

This file is to run the core for ROS

runros.sh
#! /bin/bash
cd ~/Desktop/git_test/rosws
source devel/setup.bash
roscore

This file is to start up the stage

runrosstage.sh
#! /bin/bash
cd ~/Desktop/git_test/rosws
source devel/setup.bash
echo $ROS_PACKAGE_PATH
rosrun stage_ros stageros src/se306project/world/myworld.world

This file is to start up the robot movement

runrosrobot.sh
#! /bin/bash
cd ~/Desktop/git_test/rosws
source devel/setup.bash
cd src
rosrun orchard_simulator test_robot