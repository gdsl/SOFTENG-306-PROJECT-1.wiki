# Overview  
Test Drive generates a configurable world map given user input through the GUI. The configurable world map can edit number of robots, number of animals, orchard dimensions etc.  

# Design options  
The initial plan for the generator was to create an XML file from the GUI which is then passed into the world map generator. The diagram below shows the generator process.  

### XML approach generator diagram
![](https://github.com/gdsl/SOFTENG-306-PROJECT-1/raw/documentation/images/oldGenerator.png?raw=true)  

The goal being that the ROS simulation and generator follow a modular design. The generator is supposed to be like an extensible plugin for the ROS simulation. The world map generation follows a two step procedure. It first generates an XML from the config on GUI. The XML is then used as input to generate the world and bitmap. We decided on the two step procedure because the XML document represents a saved configuration file. The XML document can be quickly edited and used to generate a different world file which is helpful if you want to edit the world file but don't have access to linux. During the design phase of the XML generator, two options were considered. A loosely coupled generator and world file or tightly coupled generator. The XML library used to parse and generate XML is TinyXML.  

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

### Design option 2
Our preferred method was to have a tightly coupled generator where the XML contains little information about the logic/details and the world map generator contains the logic.  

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
                <row_count></row_count>
                ...
            </trunk>
            ...
        </orchard>
        <robots>
            <picker_number></picker_number>
            <carrier_number></carrier_number>
        </robots>
        ...
    </models>
</world>
```
The benefit of this approach is that the XML file only specifies the number of entities to be placed in the world map and no information regarding pose, size etc is needed. All this logic is done on the Generator cpp file.

### Implemented design solution
The XML approach was implemented but discontinued because the main benefit (editing the XML document and using XML file as input instead of the GUI config) was not possible because of time constraints. As a result, it was decided to create the world file from the GUI configuration settings directly. The GUI creates a GeneratorModel class which is a C++ class which contains the logic/details needed for the Generator class. The Generator class has an instance of a GeneratorModel class and uses the information from the GeneratorModel to create the world file. The reason for this abstraction was because having all details inside one class makes it easier to test and maintain.  

![](https://github.com/gdsl/SOFTENG-306-PROJECT-1/raw/documentation/images/Generator.png?raw=true)

# How it works  
# References  
* [TinyXML](https://github.com/leethomason/tinyxml2)