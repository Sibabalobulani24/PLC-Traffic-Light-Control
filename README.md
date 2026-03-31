#  PLC-Based 4-Way Traffic Light Control System

##  Project Overview

This project presents the design and simulation of a **PLC-based 4-way traffic light control system** with pedestrian crossing functionality. The system was developed using **Siemens TIA Portal** and simulated with **S7-PLCSIM**.

The goal of the project is to improve traffic flow efficiency and safety at intersections by automating traffic light sequencing and integrating pedestrian control.


##  Objectives

* Implement traffic light sequencing for:

* East-West (EW)
* North-South (NS)
* Configure timing:

* Green: 25 seconds
* Yellow: 5 seconds
* Integrate pedestrian crossing system with push buttons
* Implement Start/Stop control functionality
* Develop a Human Machine Interface (HMI) for monitoring and control
* Include vehicle counting logic (basic implementation)



## Technologies & Tools Used

* **Siemens TIA Portal (V16 or later)**
* **S7-PLCSIM**
* **PLC Model:** S7-300 (CPU 314C-2 DP)
* **HMI:** KTP700 Basic DP



## System Functionality

* Automated traffic light control for a 4-way intersection
* Alternating green phases between NS and EW directions
* Yellow transition phases for safety
* Red light synchronization to prevent collisions
* Pedestrian crossing activation (stops all traffic)
* Start and Stop control system
* Basic vehicle counting during green phases



## System Design

The system is implemented using **ladder logic programming**, structured into multiple networks:

* **Network 1:** Start/Stop latch logic
* **Network 2:** Red light sequence
* **Network 3:** Green phase (East-West)
* **Network 4:** Yellow phase (East-West)
* **Network 5:** Green phase (North-South)
* **Network 6:** Yellow phase (North-South)
* **Network 7:** Vehicle counter logic
* **Network 8 & 9:** Cycle control and counter reset



## HMI Features

* Traffic light visual indicators
* Start/Stop control buttons
* Pedestrian request button
* System status indicator
* Timer display
* Vehicle counter display



##Results

* Traffic light sequencing operated correctly during simulation
* Start/Stop functionality worked as expected
* Vehicle counting logic responded during green phases
* System successfully demonstrated basic automation principles



## Limitations

* Pedestrian system not fully integrated
* Vehicle counting requires further improvement
* HMI design is basic and can be enhanced



## Lessons Learned

* Importance of structured PLC programming
* Effective use of timers and counters
* Role of HMI in system monitoring
* Need for proper tag management and naming



## Future Improvements

* Fully integrate pedestrian crossing system
* Improve vehicle detection and counting accuracy
* Enhance HMI design with animations
* Add real-time data logging



## Author

Sibabalo Bulani
Diploma in Computer Engineering
Cape Peninsula University of Technology





---

