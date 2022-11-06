# Overview
## Motivation

## Project Goals

## System Block Diagram

![System Block Diagram](https://github.com/dhirajbennadi/ECEN5713-FinalProjectResources/blob/main/ReportImages/SystemBlockDiagram.jpg)


# Target Build System
The target build system is Buildroot on the Server Side and Yocto on the client side. Based on the integration support of the open source projects / tools available the build system will be implemented

# Hardware Platform
The hardware to be used for the project are 2 Raspberry Pi 4 boards, one on the Server side and another on the client side. Along with the targets a sensor based on UART will be utilized. The plan is to use GPS Sensor. HiveMQ will act as the MQTT Broker on Azure Cloud.

We would like to borrow 2 Raspberry Pi boards from the department.

# Open Source Projects Used
The following open source projects will be used to build the final project:
* [Yocto](https://www.yoctoproject.org/)
* [Buildroot](https://buildroot.org/)

# Previously Discussed Content
The project would reuse the knowledge and the code base from Assignment 5 for Buildroot setup and Assignment 6 for Yocto setup. The project also makes use of the concepts on server-client communication, bash scripting for automated tests from various assignments in the course.

# New Content
The following topics will be new content with respect to the course:
* Buildroot Build for Raspberry Pi
* Yocto Build for Raspberry Pi
* UART protocol for interfacing the GPS Sensor
* Understanding and enabling communication through the MQTT Protocol

# Shared Material
I plan to utilize the information on [Raspberry Pi Setup Guide](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki) from course repository for building the Yocto Image for Raspberry Pi

# Source Code Organization
[Yocto Repository](https://github.com/cu-ecen-aeld/final-project-dhirajbennadi)  
[Buildroot Repository](https://github.com/cu-ecen-aeld/final-project-kevintom98)

[Buildroot Repository] -> Add Kevin's Final Project Repository Link

[Source Code] -> Add Dhiraj's New Repo Link

[Project Resources](https://github.com/dhirajbennadi/ECEN5713-FinalProjectResources)

# Group Overview
Tasks for Dhiraj Bennadi:

* Yocto Build on target system
* Wifi Configuration on Yocto
* Client-Server Application Development
* MQTT Protocol Library Integration

Tasks for Kevin Tom:

* Buildroot Build on Target System
* Wifi Configuration on Buildroot
* Interfacing GPS sensor through UART
* Utility Development on Client Side for Reception of Sensor Data


## Team project members:

* Dhiraj Bennadi (Embedded Software Developer)
* Kevin Tom (Embedded Hardware and Systems Engineer - The best in business)

# Schedule Page

[Project Schedule](https://github.com/cu-ecen-aeld/final-project-dhirajbennadi/wiki/Project-Schedule)