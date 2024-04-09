# 1. UML Use Case Diagrams

## Actors
1. **Main System (Central Controller)**
2. **Cars Traffic Light System**
3. **Pedestrians Traffic Light System**
4. **Checking System**
5. **Warning System**
6. **Pedestrians**
7. **Sensors**

## Use Cases

1. System Initialization
- **Actor:** Main System
- **Description:** Initializes and sets the initial states for all traffic lights and subsystems.

2. Subsystem Management
- **Actor:** Main System
- **Description:** Activate or deactivate any of the subsystems at any time.

3. Traffic Light Control
- **Actors:** Main System, Cars Traffic Light System, Pedestrians Traffic Light System
- **Description:** Manage the state of traffic lights for cars and pedestrians, ensuring they operate in a mutually exclusive manner.

4. Motion Detection and Management
- **Actors:** Main System, Checking System, Sensors
- **Description:** Monitor for car and pedestrian motion, and adjust traffic light states or other responses based on detected motion.

5. Warning and Alert Activation
- **Actors:** Main System, Warning System
- **Description:** Activate or deactivate the Warning System based on traffic conditions and system inputs.

6. Crossing the Street
- **Actors:** Pedestrians, Pedestrians Traffic Light System
- **Description:** Pedestrians request to cross the street, wait for the green signal, and then cross when safe.

![UML](https://github.com/saleemhamo/traffic-light-system/assets/55649338/d0109a61-e70e-49bb-ae24-50a611a8d9de)


---

# 2. State Machine Representation


## States

- Cars Green / Checking
- Cars Green
- Ped Green
- Warning On

## Transitions

- Pedestrians Button Pressed -> (Not Safe) -> Cars Green
- Cars Green / Checking -> (Safe) -> Ped Green
- Ped Green -> (Timeout) -> Cars Green
- Cars Green -> (Timeout) -> Warning On
- Warning On -> (Pedestrians Motion Detection) -> Cars Green
- Warning On -> (Cars Motion Detected) -> Ped Green


![states](https://github.com/saleemhamo/traffic-light-system/assets/55649338/59fd70ec-f954-4d01-84db-044c74601eaa)

---

# 3. User Stories


## Pedestrian Stories

- **Crossing Request**
  - *As a pedestrian, I want to press the crossing button so that the traffic lights can create a safe moment for me to cross the street.*

- **Cross Safely**
  - *As a pedestrian, I want to be notified by a clear signal when it's safe to cross so that I can get to the other side of the road without harm.*

- **Immediate Crossing on Low Traffic**
  - *As a pedestrian waiting at a less busy intersection, I want the system to allow me to cross sooner if there's no oncoming traffic, so that I don't have to wait unnecessarily.*

## Main System Stories

- **System Initialization**
  - *As the Main System, I want to perform a self-check and load all necessary configurations on startup so that I can ensure reliable operation throughout the day.*

- **Manage Traffic Light Control**
  - *As the Main System, I want to control the traffic lights based on the time of the day and pedestrian requests so that I can balance the flow of cars and pedestrian safety efficiently.*

- **Detect Pedestrian Presence**
  - *As the Main System, I want to automatically detect when pedestrians are waiting to cross so that I can adjust the traffic lights without needing a manual button press, improving the experience for pedestrians.*

- **Activate Warning System**
  - *As the Main System, I want to activate a warning system if pedestrians attempt to cross during unsafe times so that I can enhance pedestrian safety.*

## Sensor System Stories

- **Motion Detection**
  - *As a sensor system, I want to accurately detect the motion of cars and pedestrians so that the Main System can make informed decisions about traffic light changes.*

## Warning System Stories

- **Alert for Safety**
  - *As the Warning System, I want to issue alerts when pedestrians are in danger or crossing unsafely so that I can prevent accidents and encourage safe crossing practices.*

---

# 4. Sequence Diagrams

Sequence diagrams depict the sequence of operations in the traffic light control system, outlining the flow of control from one component to another.

---

# 5. Class Diagrams

Class diagrams provide an overview of the system's structure, showing the classes, their attributes, and the relationships between them.

---
---