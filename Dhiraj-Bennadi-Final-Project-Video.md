# Overview
This page provides an overivew of Dhiraj Bennadi's contribution for AESD Final Project

The project consists of 2 Raspberry Pi communicating GPS Sensor Data over cloud using MQTT Protocol. As part of this project, we had undertaken task to create bootable images for Rpi and I was responsible for creating the image for Rpi using the Yocto Build System. Additionally I worked on getting the necessary packages for enabling the communication of data over cloud.

# Video Outline

The follow videos contains the overview, working, challenges faced and learnings.

[Demo Video](https://youtu.be/dWZDgHP9svI)

## Challenges
Few of the challenges faced in the project were:
1. Figuring out the libraries and the packages for the working of the System (Data Transfer over cloud) and integrating with the Hive MQ CLoud Broker
2. Resolves issues with SSH enalbe to the Rpi, few of which were due to security permissions.

## Lessons Learned
1. Creation of bootable image using Yocto Framework
2. Adding Packages to the image using the bitbake recipes
3. Working with MQTT with Protocol through the Publish Susbcribe mechanism and a Cloud Broker.