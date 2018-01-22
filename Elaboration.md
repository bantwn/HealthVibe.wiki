## Elaboration
This phase explores the application's operation more extensively. More specifically, we will study how software requirements can be met. In order to better understand this phase, we will use the following diagrams. 
# Use case diagram( 2nd edition)
In this chart remain actors: Patient and Clinic from the previous use case diagram. However, the arrows include and extend because we want to better illustrate the relationships between use cases.
"Extends" is used when a case of use expands another by adding additional actions to the general use case. While the "include" relationship is used when a use case involves the behavior of another. 
![use case 2nd edition](https://user-images.githubusercontent.com/33668598/35241755-2efbdaba-ffc0-11e7-800e-a921152e906f.png)
# Class diagram(2nd edition)
In addition to the Patient and Call Emergency classes, the Clinic class is added to this chart. Added to this class its properties and functions. This class is very important because this is the basic class that will then associate the user / patient with the user / clinic and will result in the operation of the application. 
![class diagram 2nd edition](https://user-images.githubusercontent.com/33668598/35241848-895ad33a-ffc0-11e7-8fd8-ae32f619013b.png)
# Object diagram(1st edition)
An object diagram is a snapshot of the system at a time when objects from classes in a class diagram are displayed as well as the links between the objects derived from the relationships between the classes. It is basically an example to understand or explain a class diagram. The objects are the same as the classes except that in front of the class name we put the name of the object and a colon. 
The diagram below discusses the process of registering and connecting a user / patient to the application.
![object diagram 1st](https://user-images.githubusercontent.com/33668598/35242214-9b539dbe-ffc1-11e7-8c71-f1570a4a1b64.png)
# Collaboration diagram(1st edition)
The Collaboration chart is a diagram that emphasizes the structural organization of the objects. The diagram depicts: patient, clinic, application, medical history, Available button for clinics and Call Emergency for patients. 
![collaboration diagram 1st edition](https://user-images.githubusercontent.com/33668598/35242336-f1464294-ffc1-11e7-8cc1-9916a8f15dbf.png)
# Sequence diagram(1st edition)
The Series Diagram is a time representation of objects and their interactions. Sequence diagrams show the interaction of objects through messaging. 
![sequence diagram 1st](https://user-images.githubusercontent.com/33668598/35242428-367a46f8-ffc2-11e7-8c42-b2a08d9c66b0.png)
# Activity diagram(1st edition)
Represents the flow of actions that take place in the system, what activities can be done at the same time, and when there are alternative paths: conditions, decision points, and parallel execution of actions. It records a specific business process or the dynamics of a group of objects. 

![activity diagram 1st](https://user-images.githubusercontent.com/33668598/35242536-86e32894-ffc2-11e7-8888-e8e09685523b.png)
# Statechart diagram(1st edition)
State machine diagrams are used for a class to model the dynamic behavior of the objects of a class and how their status changes as event feedback. A state machine diagram depicts the system as a finite state machine and includes: 
* Various situations where the object can be found during operation 
* Transitions of the object from one state to the other in response to internal or external events / events 
* Activities that may react to different events 
This specific status chart concerns the Call Emergency object. It is a basic subject of the application so it was chosen to be studied in the diagram below. 
![statechart diagram 1st](https://user-images.githubusercontent.com/33668598/35242749-2bd4c7d6-ffc3-11e7-81ee-495382391681.png)
# Component diagram(1st edition)
This diagram represents the structure of the code. Component is a physical code implementation unit. These diagrams represent the physical separation of the system. Furthermore, interconnections between components, including components, binary code components, and executable components, are represented. 
![component diagram 1st](https://user-images.githubusercontent.com/33668598/35242961-ec9ba3a4-ffc3-11e7-89e1-5507a02673ab.png)



