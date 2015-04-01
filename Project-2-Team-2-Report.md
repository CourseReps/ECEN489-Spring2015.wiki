##Introduction
The goal of this project is to utilize directional antennas to read mac addresses within a more focused, controlled location, and to match the captured address to a person’s face.  Doing this can not only give a more accurate estimate of an area’s population, but it can also track the number of times a single person walks through the area within a chosen time period by matching their device’s mac address to their face.  

This project will be build on top of Project 1 using statistics/ analytics of MACs. Four sensing stations will be set up to focus on a central area. When a MAC address is sensed in this overlapped area, a picture will be taken using a camera next to an attention-getter, namely a TV. This system will try to link a person to the mac address and possibly the image.


##Microcontroller
The purpose of using the microcontroller for this project is to create a ping sensor that will send an alert out when someone walks into the area. The microcontroller used for this project is the Teensy 2.0++ which uses the Arduino IDE and is compatible with most of Arduino’s libraries. Pictured below is the Parallax Ping Sensor being used and the Teensy2.0++.

![](http://i.imgur.com/q7D7qdu.jpg)

The ping sensor is a device that measures how far away an object is. The way it measures distance is by measuring the time it takes, in microseconds, for the echo of the sound that the ultrasonic speaker emits to return to the microphone. The time is then converted to inches or your desired distance scale by a simple conversion. For converting to inches, according to the Parallax Ping Sensor datasheet, there are 73.746 microseconds per inch.

In testing, we found that the maximum distance that the ping sensor can detect was 145in. However, detecting a person was not stable at that distance. We found that an appropriate distance to accurately detect a person in the ping’s sensing region was about 80in. The ping’s readings can be read from the Arduino’s Serial Monitor, however, for this project we needed to interface the information being read by the Teensy with a Java program so the alert could be sent to the server. We used the Arduino’s serial ports for java to read the information from the Teensy. The RxTx library was used in order to make the serial communication possible between Arduino and Java. 

After successfully being able to read the distance information in the Java program, the code was developed in order to communicate with a server via an IP address and only send an alert when the distance read by the ping sensor was in range. For the project, we set up the ping sensors in an ‘X’ shape all pointing toward a center at about 80 inches from the sensors. The range for the triggered alert is for the distance of the person walking in to be to less than or equal to 96 inches. This way, the sensors are sure to only be triggered when someone walks into the center. What the final Java code does is that it reads the ping in when the sensor detects someone in its line of vision and sends a JSON object to the collector on the NUC which communicates the Ping command to the server. The server then sends an OpenCV command out for the picture to be taken.

## Server & Communication Handlers
The Linux Server is organized by utilizing three different clients (collectors) that connect to the micro controller, an android device, and the main server. This is a multi-threaded program that is initiated by a master class.

##### Handshaking between interfaces
JSON objects is utilized as the interface handshaking for this project. The specific library API used is  org.json.simple. Lastly, to parse the JSON Object, a function tokenizes the object into a hashmap of strings.

##### Connection of Ping Sensor to Server Handler to Server
The micro controller sends a JSON object whenever a ping signal is activated. The sensor communication handler then sends a JSON object to the Server which recognizes the command and sends a JSON object to the server handler which communicates to the OpenCV to take a picture.

##### Connection of OpenCV to Server Handler to Server
The OpenCV application sends a filename to the communication server handler through a FTP connection and the server again receives and stores the image.

##### The Main Server
The main server, apart from being the decision making control system, will store the information retrieved from the OpenCV application into a sqlite database. The database will contain the PB that handled the information, the timestamp, MAC address, filename and RSSI.





##OpenCV Face Detection - Android Device


![image](http://mymobilerobots.com/myblog/wp-content/uploads/2013/02/tutorial-opencv-2-4-3-face-tracking-detection-video-capture-console-using-vs-2010-c.png)  


For Team 2, the OpenCV portion of the project involved using an android device to process commands from the server, utilize the camera on the device to recognize a person’s face and then take a picture of that person.  After taking the person’s picture, the android device will send the picture back to the server for it to be processed and matched with a mac address corresponding to that person.   
	There are a number of steps involved with implementing this process, including creating an Android app that utilizes OpenCV to recognize faces, implementing a system that triggers that app to capture an image after recognizing a face, followed by implementing the communications process between the server and the android device.  The final steps are integrating these three main steps into a working section of the final overall project.  
####Recognize Faces in OpenCV   
In order to begin using OpenCV facial recognition software on the android device, you must first download the proper OpenCV Android SDK, and create a dependency in your android project that points to the SDK.  After doing that, the OpenCV website includes plenty of helpful documentation and instructions with how to implement their software.  

The android application uses an OpenCV camera view provided by the SDK, and looks at various features of the images captured within the camera view.  The application then compares these features to OpenCV facial recognition raw data (in our case we used the haarcascade_frontalface_default.xml).  If certain conditions are met in the comparison, i.e. a person’s face is captured in the image, the camera view will show a bright green box around the person’s face indicating that it is, in fact, a human face.
####Android/Server Communications  

This portion of the application was designed to implement commands and responses between the android and the server.  This process was implemented in the following order:   

**Android/Server Communications Workflow**

1. Start application and connect to the server through sockets. 

2. Send a command telling the server that the android is ready to receive commands along with the android device id.

3. Receive a command from the server that triggers the picture of a person’s face to be captured.

4. Capture an image of a single person and send the filename of the image to the server as confirmation and as a pointer to the image in an FTP server.   
Then the process is complete and we are ready to continue receiving commands from the server.  The format for the JSON communications is as follows:

Facial Recognition Receive JSON  
  
{  
	“command”:	 “takePicture”,  
	“timestamp”:  123456789  
}  
  
Facial Recognition Send JSON    
  
{  
	“command”:	 “connect”,  
	“deviceName”:  “deviceName”  
}  
  
{    
	“command”:	 “filename”,  
	“filename”:  “deviceName_123456789”  
}  
  

In the end we were able to get this entire portion of the project function properly.  All project code for the OpenCV portion of the project can be found in our project 2 team 2 folder in Github. 

## RF Antenna  

The goal of this portion of the project is to focus the antenna to read MAC addresses in a specific direction as opposed to reading MAC addresses from a radius around the network card.  This will be used in conjunction with antennas from other teams to create an overlap area so that we can see MAC addresses in a given area.   


In order to make the antenna directional an antenna design called a "Cantenna," was used, which is a variation of a circular waveguide. The Cantenna is plugged into the external receiver that was purchased to be used for the NUCs from project 1.  This documentation can be found there.    


![](http://pictures.aircrack-ng.org/tuto/cantenna/pic2.jpg)
**The Cantenna**   


Attenuators were intended to be used to focus the Cantennas into a very specific range.  Upon testing, we discovered that the antennas produced had internal radiation or included an internal antenna, which allowed them to continue radiating without the use of an external antenna.  This means that we cannot guarantee that the results are obtained from the Cantenna or the receiver that we are connected to.   

#Conclusion
This project was a complete learning experience since it dealt with having to interface software and hardware components, unlike the previous project which focused on the exchange of data and the only external hardware component being used was the Android phone data mules. Previously, we learned how to communicate between Client and Server applications using sockets. This time we gained an understanding of another form of communication. Along the development of this project, we learned about the ability to communicate through serial ports between the Teensy (which to some extent is the same as the Arduino) and a Java program. The capability to do this along with socket communication opens up many doors to different ideas and projects.  