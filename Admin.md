<a name='Group-Details'/>
## Group Details
 
**Wesley Yep (co-leader)**  
Github ID: [WesleyYep](http://github.com/WesleyYep)  
UPI: wyep266  
UoA ID: 5870267  
Role: _Testing Manager_ - Organise the development and management of unit tests and acceptance testing (NOTE - everyone will be involved in testing)  
  
**Elliot Whiley (co-leader)**  
Github ID: [ElliotWhiley](http://github.com/ElliotWhiley)   
UPI: ewhi352  
UoA ID: 8369101  
Role: _Wiki Manager_ - Manages quality, formatting and uploading of GitHub wiki documents  
  
**Yeu-Shin (Guyver) Fu**  
Github ID: [gdsl](http://github.com/gdsl)   
UPI: yfu959  
UoA ID: 2907626   
Role: _Code Manager_ - Ensures our code looks tidy, adheres to coding standards and patterns and follows a cohesive style  
  
**John Law**  
Github ID: [Wal8800](http://github.com/Wal8800)   
UPI: klaw428  
UoA ID: 8420173  
Role: _Requirements & Innovation Manager_ - Ensures our project fulfills the requirements and manages innovation within the project
  
**Chang Kon Han**  
Github ID: [changkon](http://github.com/changkon)   
UPI: chan743  
UoA ID:   
Role: _Interface Manager_ - Manages the development of the user interface to display system status   
  
**Nikhil Prasad**  
Github ID: [nikhilprasad1](http://github.com/nikhilprasad1)   
UPI: npra508  
UoA ID: 6718005  
Role: _Project/Plan Manager_ - Manage the Microsoft Project document and continually update the project plan from our progress on GitHub 
  
**Paul Joo**  
Github ID: [GetOffMyGit](https://github.com/GetOffMyGit)   
UPI: hjoo488  
UoA ID: 6882497  
Role: _User Manual & Presentation Manager_ - Responsible for ensuring the user manual stays up to date, and creating presentations for weekly updates and alpha/final demo   
  
**Lennon Chen**  
Github ID: [lyuraurora](http://github.com/lyuraurora)   
UPI: jche671  
UoA ID:   
Role: _Integration Manager_ - Manages the integration of code so that all sections of the project fit together and work well   


<a name='Meeting-Times'/>
## Meeting Times

Team timetable:
- Green = all free
- Yellow = all free if no 306 lecture    
- Red = not free   

![](http://i.imgur.com/3aNMmy9.png?1)


Regular scheduled meeting times outlined below, additional meetings organised as required:

1. Monday: 11:00am - 12:00pm
2. Thursday: 1:00pm - 2:00pm


<a name='Meeting-Minutes'/>
## Meeting Minutes

### Monday 24 August, 2015

**Members**

- Absent
  - None

**Discussion**

- Pass spawn position info to all robots
- Prepare for final demo
- More tests!
- Documentation

**Assigned Tasks**

| Member      | Task                                                                               |
|-------------|------------------------------------------------------------------------------------|
| Everyone | Testing |
| Everyone | Documentation for design features you have worked on |
| Elliot | Formatting |
| Chang Kon | Remove weeds after picked |
| Nikhil/Chang Kon | Picker/carrier detect weeds in front blocking their path - send message to worker to pick the weed |
| Lennon | Implement neighbour robot - moves into row every ~minute to inspect the robot |
| Elliot | Spinner limits |
| Wesley | World file generator |
| John | Worker robot |
| Paul | Tidy up weeds |
| Paul | Write user manual |


---

### Thursday 20 August, 2015

**Members**

- Absent
  - None

**Discussion**

- Pickers move from driveway to their allocated row node all at the same time
- Divide picker/carrier work up depending on number of robots generated
- Everyone add to documentation of major design decisions

**Assigned Tasks**

| Member      | Task                                                                               |
|-------------|------------------------------------------------------------------------------------|
| Everyone | Documentation |
| Lennon/John | Divide work up between pickers/carriers |
| Elliot | Implement cat |
| John | Work on implementing other types of humans |
| Chang Kon/Wesley | Finish configurable world file/generator |
| Guyver/Nikhil | Finish obstacle detection/avoidance + picker routing |
| Paul | Implement randomly generated weeds |

---

### Monday 17 August, 2015

**Members**

- Absent
  - Chang Kon

**Discussion**

- Increase space between orchard rows and environment boundary (on all sides)
- Add trained worker robot - picks up kiwifruit tat robots miss
- Add cat robot - slightly different behaviour to dog
- Prepare for update presentation
- Add more specialised functionality to Robot/Human/Animal classes
- Make driveway bigger
- Add 'beacon' nodes to end of orchard rows to guide robots - robots store queue of beacon nodes and remove each one after visiting it
- Spawn robots at driveway

**Assigned Tasks**

| Member      | Task                                                                               |
|-------------|------------------------------------------------------------------------------------|
| Paul | Dynamically add elements to panel based on number of robots created |
| Guyver | Robot detection/avoidance |
| Lennon/John/Nikhil | Picker/carrier navigate around environment/divide up work & create invisible nodes around sides of orchard for navigation |
| Chang Kon/Elliot | Configurable world file - create based on values entered in GUI |
| Wesley | Working with Paul on GUI, integrating with configurable settings, extra human and animal behaviours |

---

### Thursday 13 August, 2015

**Members**

- Absent
  - None

**Discussion**

- Everyone working on 370 assignment over weekend, continue working on 306 next Monday

**Assigned Tasks**

| Member      | Task                                                                               |
|-------------|------------------------------------------------------------------------------------|
| All | Add tasks to 'TO DO' wiki issue to start on after the weekend |

---

### Monday 10 August, 2015

**Members**

- Absent
  - None

**Discussion**

- Progress reports and further task assignments
- Must get testing and GUI sorted by thursday
- Alpha demo requirements up on Piazza
- Each member should have some visual 'evidence' of something they've been working on for the alpha demo
- Each member should have written atleast 1 unit test before the alpha demo

**Assigned Tasks**

| Member      | Task                                                                               |
|-------------|------------------------------------------------------------------------------------|
| Wesley, Elliot, Paul, Lennon | Display robot status in GUI |
| Guyver, Nikhil | Refine robot movement + interaction between picker and carrier |
| Chang Kon | Obtain info from robot laser sensors |
| John | Testing framework |
| All | Unit testing |

---

### Thursday 6 August, 2015

**Members**

- Absent
  - None

**Discussion**

- Class hierarchy (refer to Wiki Issues for diagram)
- Feedback on project plan

**Assigned Tasks**

| Member      | Task                                                                               |
|-------------|------------------------------------------------------------------------------------|
| Wesley | Create GUI to show system status |
| John | Implement dog robot |
| Paul, Elliot | Log system status to show robot behaviour |
| Guyver, Nikhil | Implement picker/carrier behaviour |
| Elliot | Finalise Project Plan |
| All | Research how to use google test framework |

---

### Tuesday 4 August, 2015

**Members**

- Absent
  - Wesley (excused - bio lab)

**Discussion**

- Prepared for 5 min presentation (who says what etc.)

**Assigned Tasks**

| Member      | Task                                                                               |
|-------------|------------------------------------------------------------------------------------|
| All              | Continue with previously assigned tasks |
| Elliot/Chang Kon | Add innovative feature to Gantt chart |
| Elliot/Chang Kon | push advanced functionality further down Gantt chart (split alpha requirements from final requirements) |
| Elliot | Add google docs to wiki | 

---

**Members**

- Absent
  - Paul (excused - sick)

**Discussion**

- Assigned members to low-level tasks
- Gantt/WBS feedback
- Create 'alpha' branch for stable project which meets alpha requirements (while we continue to develop on Nightly)
- Consistent package name: 'se306project'
- Test the code of the other group once finished (e.g. group 1 works on robot nodes, group 2 works on environment, then after development group 1 tests the work of group 2 and vice versa)

**Assigned Tasks**

| Member      | Task                                                                               |
|-------------|------------------------------------------------------------------------------------|
| All | Start coding! (preferably peer programming to make sure our fundamentals are solid) |
| Guyver/Nikhil/John/Chang Kon | Implement robot nodes class hierarchy and basic alpha behaviour |
| Elliot/Wesley/Lennon/Paul | Simulate basic bitmap environment | 

---

### Thursday 30 July, 2015

**Members**

- Absent
  - None

**Discussion**

- Planned presentation for next tuesday
- Draft project plan (identify task dependencies/workflow etc.)
- Overall structure - humans/dogs as robots etc.
- Push to 'Nightly' branch, with ~weekly merge with Master branch

**Assigned Tasks**

| Member      | Task                                                                               |
|-------------|------------------------------------------------------------------------------------|
| All | Try get workspace from Git running on your own computer |
| All | Keep learning ROS and C++ |
| Elliot | Work on WBS / Gantt Chart |
| Paul | Prepare PowerPoint slides for next tuesday's presentation |   

---

### Monday 27 July, 2015

**Members**

- Absent
  - None

**Discussion**

- We are team 'Test Drive'
- Assigned team roles - refer to 'Group Details' wiki page
- Using Catkin for build automation and GoogleTest for testing

**Assigned Tasks**

| Member      | Task                                                                               |
|-------------|------------------------------------------------------------------------------------|
| All         | Contribute to 'Requirements, Assumptions, and Tasks' Google Doc                    |
| All         | Keep learning ROS and C++                                                          |
--- 

### Wednesday 22 July, 2015

**Members**

- Absent
  - None

**Discussion**

- Greetings/learn each other's names
- Weekly meeting time: Monday 11am-12pm
- Co-leaders: Wesley and Elliot

**Assigned Tasks**

| Member      | Task                                                                               |
|-------------|------------------------------------------------------------------------------------|
| All         | Setup ROS on home PCs/laptops                                                      |
| All         | Re-learn Git                                                                       |
| All         | Brainstorm breakdown of project tasks                                              |
| Elliot      | Find common breaks for alternative meeting times                                   |