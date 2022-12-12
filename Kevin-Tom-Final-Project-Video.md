# Overview
This page provides an overivew of Kevin Tom's contribution for AESD Final Project.  
We had 2 Raspberry Pis communicating over MQTT to transfer sensor data. As part of this project, we had undertaken task to create bootable images for Rpi and I was responsible for creating the image for RPi using the Buildroot Build System. 
I worked on interfacing the UART sensor with RPi and transfer data over cloud.


# Video Outline

[Kevin-AESD Demo](https://www.youtube.com/watch?v=Nyf5P5BWBTQ)  
Please skip to 1:30min

## Challenges
The following were main challenges that I faced during the course of this project 
1. **Connecting RPi to Wifi** : RPi was not connecting to Wifi automatically, I had to setup other libraries along with the one mentioned in the guide to make WiFi work.
2. **Interfacing with HiveMQ** : Configuring the Buildroot system to interface with HiveMQ was another challenge that I worked on.
3. **GPS Data** : The GPS data was raw and needed parsing to get useful information from it. There we calculations involved to convert raw data to actual usable coordinates.


## Lessons Learned
1. Creating bootable hardware image using Buildroot.
2. Installing packages on Buildroot (both inbuilt and external).
3. Interfacing of serial  devices with linux systems.
4. Working with MQTT, support libraries and publish/subscribe model.
