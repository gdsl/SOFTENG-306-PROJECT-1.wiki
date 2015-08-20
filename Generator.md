# Overview  
Test Drive generates a configurable world map given an XML input. Uses the TinyXML library for XML generation and parsing.  

![](https://github.com/gdsl/SOFTENG-306-PROJECT-1/raw/documentation/images/Generator.png?raw=true)  

# Design options  
The goal for our ROS simulation and generator was to follow a modular design. The generator is supposed to be like an extensible plugin for the ROS simulation. The world map generation follows a two step procedure. It first generates an XML from the config on GUI. The XML is then used as input to generate the world and bitmap. We decided on the two step procedure because the XML document represents a saved configuration file. The XML document can be quickly edited and used to generate a different world file which is helpful if you want to edit the world file but don't have access to linux. During the design phase of the XML generator, two options were considered. A loosely coupled generator and world file or tightly coupled generator.  

Each design options have advantages and disadvantages but we decided to use the tightly coupled generator. 

### Design option 1  
Loosely coupled generator. The XML would contain most of the information that is to be inside the world file. A template XML is shown below:  
```
<?xml version="1.1" encoding="UTF-8"?>
<world>
    <resolution>0.02</resolution>
    <interval_sim>100</interval_sim>
    <interval_real>100</interval_real>
    <paused>0</paused>
    <models>
        <orchard>
            <trunk>
                <pose></pose>
                ...
            </trunk>
            ...
        </orchard>
        <robots>
            <CarrierRobot>
                <pose></pose>
                <color></color>
                <size></size>
            </CarrierRobot>
        </robots>
        ...
    </models>
</world>
```
The disadvantage of this approach is it contains all the information needed for the world file, however, with this much information, it is better to create the world file instead.
# How it works  
# References  
* [TinyXML](https://github.com/leethomason/tinyxml2)