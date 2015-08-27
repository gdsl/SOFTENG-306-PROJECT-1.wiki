## Creating unit test cpp file

_Example:_

refer to test/testRobot.cpp or example code in 4.Writing tests http://wiki.ros.org/gtest

## Configuring the CMakefile for testing

First add all the .cpp file that you are testing as libraries in the CMakefile. Make sure the libraries name is not the same as the executable name ie PickerRobotLib instead of PickerRobot

_Example:_

add_library(PickerRobotLib src/PickerRobot.cpp)

target_link_libraries(PickerRobotLib Robot Entity ${catkin_LIBRARIES})  

Then add the unit test file within the CATKIN_ENABLE_TESTING by adding these line  

catkin_add_gtest(name_of_test, test/name_of_test.cpp)
target_link_libraries(name_of_test lib1 ${catkin_LIBRARIES})

_Example:_

catkin_add_gtest(testRobot test/testRobot.cpp)

target_link_libraries(testRobot PickerRobotLib ${catkin_LIBRARIES})

## Building and running the unit test (in the rosws directory)

**To build and run all tests, run script test.sh in se306project directory**

Or:   

To build all the test

catkin_make tests

To run all the test in your workspace

catkin_make run_tests

To run all the test for a particular package

catkin_make run_tests_se306project

To run a particular test

catkin_make run_tests_se306project_gtest_testRobot

#### Resources

* http://docs.ros.org/api/catkin/html/howto/format2/index.html#configuring-and-running-unit-tests
* http://wiki.ros.org/gtest