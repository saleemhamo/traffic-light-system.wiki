*Project for ENG5220: Real Time Embedded Programming*

**Team Number:** 4

**Team Members:**
- Saleem Hamo (2944943H)
- Omar Abdelkrim (2931789A)
- Alexandru-Mihai Sava (2955854S)
- Miguel Rosa (2849121R)

*Date: March 24, 2024*

## Contents

1. [Introduction](#1-introduction)
    - [Project Overview](#11-project-overview)
    - [Document Purpose](#12-document-purpose)
2. [Project Phases](#2-project-phases)
    - [Requirements Gathering and Analysis](#21-requirements-gathering-and-analysis)
    - [System Design](#22-system-design)
    - [Implementation](#23-implementation)
    - [Testing](#24-testing)
    - [Deployment](#25-deployment)
    - [Maintenance and Support](#26-maintenance-and-support)
3. [System Architecture and Design](#3-system-architecture-and-design)
    - [UML Use Case Diagrams](#31-uml-use-case-diagrams)
    - [User Stories](#32-user-stories)
    - [State Machine Representation](#33-state-machine-representation)
    - [Sequence Diagrams](#34-sequence-diagrams)
    - [Class Diagrams](#35-class-diagrams)
4. [Implementation Details](#4-implementation-details)
    - [Hardware Setup](#41-hardware-setup)
    - [Software Development](#42-software-development)
5. [Testing](#5-testing)
    - [Unit Testing](#51-unit-testing)
    - [Integration Testing](#52-integration-testing)
    - [System Testing](#53-system-testing)

---
---

## 1. Introduction

### Project Overview

The Traffic Light Control System aims to develop an advanced real-time responsive traffic management solution. This initiative focuses on reducing the time spent by individuals at traffic signals, thereby enhancing road safety and efficiency. By integrating technologies like Real-Time Operating Systems (RTOS), Inter-Process Communication (IPC), MQTT protocol, and computer vision via OpenCV on a Raspberry Pi platform, the project aims to optimize traffic flow and reduce pedestrian waiting times, ensuring safety and traffic efficiency.

### Document Purpose

The purpose of this document is to provide a comprehensive overview of the Traffic Light Control System project, including its objectives, methodologies, and phases. It serves as a guideline for project implementation and ensures that all team members have a clear understanding of the project's goals and requirements.

---
---

## 2. Project Phases

#### 1. Requirements Gathering and Analysis

This phase involves identifying the specific requirements for the traffic light control system. It includes understanding the current traffic and pedestrian flow, technology constraints, and safety regulations.

#### 2. System Design

The design phase outlines the system architecture, including hardware and software specifications, data flow diagrams, and system interfaces.

#### 3. Implementation

This phase involves the actual construction of the traffic light control system, including coding, assembling hardware components, and integrating various system modules.

#### 4. Testing

Testing includes unit testing, integration testing, and system testing to ensure that the system meets all requirements and functions correctly under various conditions.

#### 5. Deployment

Deployment involves installing the traffic light control system at designated locations and ensuring its proper integration with existing infrastructure.

#### 6. Maintenance and Support

This final phase involves regular maintenance and updates to the system, as well as providing support to address any issues that arise during operation.

---
---

## 3. System Architecture and Design

### 3.1 UML Use Case Diagrams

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

### 3.2 User Stories

User stories describe the various scenarios in which the traffic light control system will be used, from the perspectives of different stakeholders.

---

### 3.3 State Machine Representation

This section provides the state machine diagrams, showing the different states of the traffic light control system and transitions between them.

---

### 3.4 Sequence Diagrams

Sequence diagrams depict the sequence of operations in the traffic light control system, outlining the flow of control from one component to another.

---

### 3.5 Class Diagrams

Class diagrams provide an overview of the system's structure, showing the classes, their attributes, and the relationships between them.

---
---

## 4. Implementation Details

### 4.1 Hardware Setup

This section details the hardware components used in the traffic light control system, including specifications and setup instructions.

### 4.2 Software Development

Here, the software development process is outlined, including the programming languages used, libraries, and development tools
