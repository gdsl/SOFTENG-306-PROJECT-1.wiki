# Testing  
Test Drive uses the Google Test framework and rostest.  

## Setup  
In the package.xml file, add in the following line if it isn't there already  
```
<test_depend>rosunit</test_depend>
```
This line adds the rosunit package to testing build phase. rosunit is needed for gtest which is a pure C++ testing framework. No ROS environment is available.  

To add rostest, edit the package.xml and add in the following line  
```
<test_depend>rostest</test_depend>
```
Now that rosunit and rostest has been added to the build phase, edit the CMakeLists.txt file and insert in the following lines if it isn't there already  
```
if (CATKIN_ENABLE_TESTING)
  find_package(catkin REQUIRED COMPONENTS rostest)
  # Add test code below
endif()
```
The _find_package(catkin REQUIRED COMPONENTS rostest)_ is needed so that it finds the rostest package
## Test types  
There are a few types of tests used in Test Drive.
* rostest (used when roscore is needed to run the test)
* gtest (used when roscore is not needed)

### Which one to use?  
Use rostest if you need to include ros and use gtest if you don't need gtest. Look into the guides below for more information.  

## Guide  
* [Acceptance Test](Acceptance Tests)
* [Unit Test](How to run and create unit tests)

## Resources
[ROS package configuration](http://docs.ros.org/jade/api/catkin/html/howto/format2/index.html)  
[rostest](http://wiki.ros.org/rostest)  
[google test](https://code.google.com/p/googletest/)