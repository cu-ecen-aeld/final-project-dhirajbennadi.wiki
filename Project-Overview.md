TBD: Fill in all sections below, Writing "N/A" if a section is not applicable to your project.

# Overview
TBD: Add your project overview, including goals and motivation.
Include at least one block diagram showing all hardware components and interactions.

## System Block Diagram

![System Block Diagram](https://github.com/dhirajbennadi/ECEN5713-FinalProjectResources/blob/main/ReportImages/SystemBlockDiagram.jpg)


# Target Build System
The target build system is Buildroot on the Server Side and Yocto on the client side. Based on the integration support of the open source projects / tools available the build system will be implemented

# Hardware Platform
The hardware to be used for the project are 2 Raspberry Pi 4 boards, one on the Server side and another on the client side. Along with the targets a sensor based on UART will be utilized. The plan is to use GPS Sensor. HiveMQ will act as the MQTT Broker on Azure Cloud.

We would like to borrow 2 Raspberry Pi boards from the department.

# Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

# Previously Discussed Content
The project would reuse the knowledge and the code base from Assignment 5 for Buildroot setup and Assignment 6 for Yocto setup. The project also makes use of the concepts on server-client communication, bash scripting for automated tests from various assignments in the course.

# New Content
The following topics will be new content with respect to the course:
* Buildroot Build for Raspberry Pi
* Yocto Build for Raspberry Pi
* UART protocol for interfacing the GPS Sensor
* Understanding and enabling communication through the MQTT Protocol

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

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