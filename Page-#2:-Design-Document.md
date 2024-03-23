# 1. UML Use Case Diagrams

#### Actors
1. **Main System (Central Controller)**
2. **Cars Traffic Light System**
3. **Pedestrians Traffic Light System**
4. **Checking System**
5. **Warning System**
6. **Pedestrians**
7. **Sensors**

#### Use Cases

##### 1. System Initialization
- **Actor:** Main System
- **Description:** Initializes and sets the initial states for all traffic lights and subsystems.

##### 2. Subsystem Management
- **Actor:** Main System
- **Description:** Activate or deactivate any of the subsystems at any time.

##### 3. Traffic Light Control
- **Actors:** Main System, Cars Traffic Light System, Pedestrians Traffic Light System
- **Description:** Manage the state of traffic lights for cars and pedestrians, ensuring they operate in a mutually exclusive manner.

##### 4. Motion Detection and Management
- **Actors:** Main System, Checking System, Sensors
- **Description:** Monitor for car and pedestrian motion, and adjust traffic light states or other responses based on detected motion.

##### 5. Warning and Alert Activation
- **Actors:** Main System, Warning System
- **Description:** Activate or deactivate the Warning System based on traffic conditions and system inputs.

##### 6. Crossing the Street
- **Actors:** Pedestrians, Pedestrians Traffic Light System
- **Description:** Pedestrians request to cross the street, wait for the green signal, and then cross when safe.

---

# 2. User Stories

User stories describe the various scenarios in which the traffic light control system will be used, from the perspectives of different stakeholders.

---

# 3. State Machine Representation

This section provides the state machine diagrams, showing the different states of the traffic light control system and transitions between them.

---

# 4. Sequence Diagrams

Sequence diagrams depict the sequence of operations in the traffic light control system, outlining the flow of control from one component to another.

---

# 5. Class Diagrams

Class diagrams provide an overview of the system's structure, showing the classes, their attributes, and the relationships between them.

---
---