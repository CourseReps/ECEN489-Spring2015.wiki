# Project 2 Overview

The goal of this project was to assign a MAC address to a particular person who's picture and MAC address are stored as a pair in a database. This is accomplished using four subsystems: A RF antenna, a linux server, a microcontroller with a distance sensor, and a face detection program.

The antennas used to collect the MAC addresses are cantennas. The cantennas are used to direct the range of the WIFI card to a very specific location. There are four different cantennas directed to the specific location. Each of these cantennas has a ping sensor mounted to it that is controlled by a microcontroller. The ping sensors will also be directed at the same location as the cantennas. All of the data from the four WIFI cards/cantennas and ping sensors will be sent to the server. When all of the WIFI cards are currently receiving the same MAC address and all four ping sensors indicate that a person is standing in a specific location the server will alert the face detection software which will turn on, locate the face of the person who's MAC address has been identified, take a picture of the person, and match and store that person's picture with their MAC address.

## RF Antenna
A directional antenna (Cantenna) is chosen in order to capture the MAC addresses that are only in the area of interest. "TP-LINK TL-WN722N" wifi card requires very little signal strength to receive packets correctly; therefore, attenuators or power dividers must be used to limit the gain of the antenna, so that the footprint of the cantenna does not cover too much area in the radial direction of the cantenna.

When performing the experiment to determine the attenuation required to build the power divider, it was found that the "TP-LINK TL-WN722N" wifi card has very poor isolation to stop RF signal from "leaking" into the chipset. It means that even without any antenna attached to the wifi card, it is still capable of capturing the packets over the air. It may be a nice feature for day to day wifi use, but "leaky" wifi card is not the best choice for this project.In the tempt to fix the "leakage", copper tape was wrapped all around the wifi card, and the tape was connected to the ground, but it did not stop the RF signal from getting into the wifi card. It is suspected that the currents formed on the copper tape when the RF signal is incident to the copper, and the wrapped copper tape is acting like a cavity resonator; therefore, attenuators or power dividers are not used at the end.

Received Signal Strength Indicator (RSSI) of the captured packet is used to determine the distance between the device and the antennas. RSSI values recevied by all four wifi cards reveal if a device is in the center of the area of interest because all four RSSI values are the closest to each other only when the device is the center.

## Sensing Box/Server
The sensing box communicates with all of the subsystems and serves as a messenger between the sensors (antenna, ping sensor/microcontroller) and the server.

As far as wireless sniffing is concerned, the sensing boxes detect source mac address and RSSI information.

The server collects information from all of the sensing boxes and stores that information in a database.  Additionally, when a mac address is detected on all four sensing boxes and the ping sensors have been activated, a request is made to the facial recognition subsystem.  If an image is returned, that filename is stored in the database. 

## Microcontroller/Distance Sensor

The microcontroller used is a Teensy 2.0++ being programmed using the Arduino IDE.

### Initial Plans

This microcontroller was originally going to be used to dynamically modify the gain of the cantennas using a ADL5330 Evaluation Board. The gain would be modified based on inputs from the server. The server and the microcontroller were going to communicate using a UART connection. As needed the microcontroller would have the ability to increase or reduce the range of the WIFI card through the cantenna. This plan was never fully accomplished, however, and was given up on when it was realized the ADL5330 board would not accomplish our goals.

### Operation

The microcontroller is now used to operate a ping distance sensor. These sensors will be mounted near each cantenna and will all be directed at a specific point to determine if a person is standing in that spot. The microcontroller communicates with a java program on a local machine using a UART connection. If someone is detected within the specified area, a 'Ping' JSON object is sent from the local machine to a collector box, which in turn alerts the server that a person has been detected.

![Fig. 1. Distance Sensor Data Flow](https://github.com/CourseReps/ECEN489-Spring2015/blob/master/Students/iandegroot/project2_distance_sensor_flow.jpg)

### Distance Specs

The ping sensors will be placed approximately 86 inches, or a little more than 7 ft, away from the target location and will be set to detect a person standing in the range of 70 to 86 inches away. Although the sensors are able to detect some objects up to 12 ft away a person is only accurately detected when they are about 7 ft away.

### Code

The code for this subsystem is located under /Students/iandegroot and is contained in three programs. ping_sensor contains the sketch which runs on the Teensy, SerialTest is the java program that receives the data on the linux machine, and Project2JSONServer is a test server that receives the JSON messages from SerialTest.

## Face Detection

The purpose of the face detection module is to segment the face of the person standing at a specified location and to upload the segmented face to the FTP server. The following modules are used for the implementation of above functionality.  
1. OpenCV module  
2. Java Client module  
[The program for the above modules can be found here](https://github.com/CourseReps/ECEN489-Spring2015/tree/master/Students/epranaykumar/Project2). The implementation of the above modules involves the following steps  
### Interface  
JSON interface is used for the communication between server and the face detection modules. [The format used for the JSON object can be found here.] (https://github.com/CourseReps/ECEN489-Spring2015/tree/master/Project2). And FTP server is used for the file transfer between the server and the face detection modules.  
  
### FaceDetection  
Haar cascade classification method is used for the detection of faces in an image. [The information about this algorithm can be found here](http://docs.opencv.org/modules/objdetect/doc/cascade_classification.html). This classifier is trained on over hundred images for the detection of faces. The OpenCV library provides the trained parameters for this classifier in the XML files which can be found at  
../OpenCV2.4.9/opencv/sources/data/haarcascades/haarcascade_frontalface_alt2.xml"  
  
The OpenCV module was written in C++ using OpenCV libraries. The module starts with capturing of an image and then runs the classifier over the image to segment the faces. The module captures the images until at least one face is detected. The segmented faces are saved in .jpg format.  
  
### JavaClient   
   
The functionality of this module is to communicate with the server using JSON objects and run the faceDetection.exe file whenever the server sends 'takepicture' command and to upload the segmented face on the FTP server when there is only one face in the image.  
  
The module starts with connecting to the server socket and then sends the device name to the server and the module waits for the "takepicture" command from the server. After receiving "takepicture" command, the module first clears the directory where the faceDetection.exe file writes the segmented faces and then runs the FaceDetection.exe file and waits until the faceDetection.exe file writes the .jpg files to that specific directory.It then uploads the .jpg file to the FTP server with the filename as timestamp.jpg.

## Conclusion:

Although there were problems with the gain attenuator board and the cantenna picking up MAC address we were able to continue the project with the same basic functionality using ping sensors. Using the ping sensors to detect if a person is physically present we were able to notify the openCV program through the server to take a picture of the person's face and send it back to the server. The MAC address could not be accurately acquired using the cantennas because the internal antenna in the wifi card has too large of a range so the picture has yet to be associated with it's respective MAC address.