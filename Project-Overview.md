# Overview
## Motivation
The wide acceptance of Internet of Things (IoT) devices has given rise to various new markets and potential for creating consumer products in every industry. Due to the massive acceptance, connecting sensors to the cloud and receiving the sensor information on client devices has become the new definition of IoT devices. Quite recently connecting Non-IoT devices has also gained massive attention. The development of such an ecosystem has tremendous potential for developers to create software around enabling the cloud communication. The purpose of this project is to create a system for capturing data from a sensor over UART Protcol and sending the data to the client over cloud. This data transfer is enabled through MQTT utilizing a publish and subscribe mechanism. The projects also establishes communication of client-server through sockets in a local network.

## Project Goals
The goals for the project are listed below:

* Building a custom Buildroot Image for Raspberry Pi
* Building a custom Yocto Image for Raspberry Pi
* Develop a client-server application for sensor data transfer
* Interface GPS Sensor through UART Protocol
* Develop application on client side for display of sensor data
* Implement the MQTT Protocol for data transfer over cloud

## System Block Diagram

![System Block Diagram](https://github.com/dhirajbennadi/ECEN5713-FinalProjectResources/blob/main/ReportImages/SystemBlockDiagram2.jpg)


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
We plan to utilize the information on [Raspberry Pi Setup Guide](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki) from course repository for building the Yocto Image for Raspberry Pi.  
We will also be using [Raspberry Pi Buildroot Guide](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki) from the course support buildroot directory to build buildroot image.  

# Source Code Organization
[Yocto Repository](https://github.com/dhirajbennadi/basicRpi3ImageYocto)

[Buildroot Repository](https://github.com/cu-ecen-aeld/final-project-kevintom98)

[Source Code](https://github.com/dhirajbennadi/aesd-final-project)

[Project Resources](https://github.com/dhirajbennadi/ECEN5713-FinalProjectResources)

# Group Overview
Tasks for Dhiraj Bennadi:

* Yocto Build on target system
* Wifi Configuration on Yocto
* Client-Server Application Development
* MQTT Protocol Library Integration

Tasks for Kevin Tom: [Kevin-AESD Demo](https://www.youtube.com/watch?v=sjwLZFd43qA&ab_channel=KevinTom)

* Buildroot Build on Target System
* Wifi Configuration on Buildroot
* Interfacing GPS sensor through UART
* Utility Development on Client Side for Reception of Sensor Data


## Team project members:

* Dhiraj Bennadi (Embedded Software Developer)
* Kevin Tom (Embedded Hardware and Systems Engineer)

# Schedule Page

[Project Schedule](https://github.com/cu-ecen-aeld/final-project-dhirajbennadi/wiki/Project-Schedule)