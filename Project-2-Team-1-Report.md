##Introduction 
The focus of Project 2 is to utilize techniques developed in Project 1 to detect and identify the MAC addresses of surrounding devices in addition to associating the device to the user’s picture. Several subsystems comprise the system to accomplish this task including a main server, RF “cantennas”, an Android device using the OpenCV library, and ping sensors powered by Teensy microcontrollers.  

In order to associate a picture with a devices user, several actions must occur. A single person must enter the detection area which is surrounded by the directional antennas and ping sensors. The ping sensors will then trigger a command to the server which activates the Android devices camera. The camera snaps a picture of the person which is then processed using the OpenCV software to extract their face from the image. Finally, the antennas arranged around the detection area are used to filter out extraneous MAC addresses leaving only the present device’s MAC address. The captured MAC address is then able to be associated with that user’s picture.


##RF Can-tenna 

The goal for this component of the project was to build a directional antenna that would be able to pick up a MAC address when it was set up with three other RF Can-tennas to send signals to a certain area. Once the MAC address was detected it would be sent to the server. Our goal for this project was finally met. The RF Can-tenna group could not get a directional antenna to work with the antennas that were provided. The antenna did indeed pick up MAC addresses but picked up too many MAC addresses so it is difficult to read the one MAC address that we want. Therefore, we can pick up certain MAC addresses but to check that it is in a certain area we will make sure that all the Can-tennas are pointed in a certain direction and all four Can-tennas picked up the MAC address.

 
##Server    

###PromiscuousBox (PB)  

The Promiscuous Box part of the server subsystem handles the MAC address collecting. The current MAC addresses are collected every second and sent to the server via a JSONObject.

###JSON Server  

The JSON Server is a multi threaded server that process all of the JSONobject commands sent to it from the other subsystems, and makes decisions based on these commands. It requires each thread opened to provide a device name for the client on the other side. This allows the logic and organization required by the server.  It waits for a command from the ping sensor, at which point it checks the latest PB MAC addresses to see if there is a unique MAC address detected on all four PBs. If so, it sends a command to the Facial Recognition Software to capture an image. If there is not a unique MAC address detected, it sends a command to the PBs to adjust their antenna gain. Once the picture is taken, If a successful response is obtained from the Facial Recognition Software, the image and MAC address are then associated.  

## Facial Recognition

This module is designed on Android platform. The main functionality of this module is to take pictures in the background and process them to detect faces and also send the cropped face images to Server using FTP.  The process of developing this module involved the following steps.

I.	Creating Face Detection activity
II.	Incorporating handshaking mechanisms/ communication with the server
III.	FTP Server/Client setup

### I. Face Detection Activity

This is the main activity of this Android project. This activity was created with an OvenCV Camera View listener implemented on it, so that it handles OpenCV commands. This activity has two important overridden methods that can be used to implement image processing. 

* `onCameraViewStarted()` method is automatically called when the camera is started. This method is utilized to initialize the OpenCV dependencies.
* `onCameraFrame()` method is called whenever a new frame is generated. This method is used to call the image processing method on the newly created frame and detect faces. The face detection was done using the Haar-Cascade classifier.

### II. Communication with the Server

 The communication between the server and OpenCV involves several JSON handshake messages back and forth in sequence. Each message has a `command` key that indicates the purpose of the message. The second key of each command conveys the information to Server/Android Client.
Following is the set of commands that pass between the Server and the Android device.  

* The Android device sends a JSON connect message to the server once it is ready to take commands.
      `{
      “command”: “connect”
      “deviceName”: <deviceName>
       }`

* The Server sends a `Take Picture` command indicating the android device to start image acquisition and processing.
      `{
      “command”: “takePicture”
      “timestamp”: <time-stamp in milliseconds>
       }`

* The Android device sends a reply message once it has completed the processing on the image.

      `{
      “command”: “filename”
      “filename”: <deviceName_timestamp>
       }`

* The Android device then sends the cropped image to the Server using a FTP connection. 

### III. FTP Server/Client

An FTP server program was written in Java that hosts a FTP server at the specified IP and port, and also binds a directory of the local drive to be shared with its users. This program also creates credential for the users who connect to it. 

Similarly, an FTP client was written in java that connects and transfers the generated cropped images (faces) to the local drive of the Server. This client was written as a separate AsyncTask and integrated with the Facial detection Activity. 

This module was successfully interfaced with the server and is able to successfully communicate with the server and transfer the generated face images to server over FTP.

##Microcontroller  
Project 2 utilizes four ultrasonic ping sensors surrounding the detection area to determine if a person is standing in front of the camera. If all four ping sensors detect an object, the camera used for facial recognition takes a picture of the subject for face detection processing and MAC address association. The ping sensors are each controlled by a Teensy microcontroller which interface with the server through a client Java application.   

The ping sensors have a usable range of approximately 12 feet (144 inches) with the most accurate range at approximately 86 inches or less. This range is where the ping sensor tends to deliver the most consistent readings. Using this range, the ping sensors are placed at a location with an angle towards the floor where the floor will be at this maximum usable range.  

The Teensy microcontroller runs a script that continuously fires the ping sensor and outputs the range reading of whatever object is in front of the sensor to the serial connection. The Java application connects to the Teensy and receives the range data over the serial connection. When the range reading falls below the 86 inch threshold, meaning a person is standing in the detection area, the Java application sends a trigger message to the server. When all four sensors send a trigger to the server, the camera takes the picture for facial recognition and MAC address association.

##Conclusion