## Contents

1. [System Architecture and Design](#1-system-architecture-and-design)
    - [UML Use Case Diagrams](#11-uml-use-case-diagrams)
    - [User Stories](#12-user-stories)
    - [State Machine Representation](#13-state-machine-representation)
    - [Sequence Diagrams](#14-sequence-diagrams)
    - [Class Diagrams](#15-class-diagrams)
2. [Implementation Details](#2-implementation-details)
    - [Hardware Setup](#21-hardware-setup)
    - [Software Development](#22-software-development)
3. [Testing](#3-testing)
    - [Unit Testing](#31-unit-testing)
    - [Integration Testing](#32-integration-testing)
    - [System Testing](#33-system-testing)

---
---

## 1. System Architecture and Design

### 1.1 UML Use Case Diagrams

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

### 1.2 User Stories

User stories describe the various scenarios in which the traffic light control system will be used, from the perspectives of different stakeholders.

---

### 1.3 State Machine Representation

This section provides the state machine diagrams, showing the different states of the traffic light control system and transitions between them.

---

### 1.4 Sequence Diagrams

Sequence diagrams depict the sequence of operations in the traffic light control system, outlining the flow of control from one component to another.

---

### 1.5 Class Diagrams

Class diagrams provide an overview of the system's structure, showing the classes, their attributes, and the relationships between them.

---
---

## 2. Implementation Details

### 2.1 Hardware Setup

This section details the hardware components used in the traffic light control system, including specifications and setup instructions.

### 2.2 Software Development

Here, the software development process is outlined, including the programming languages used, libraries, and development tools
