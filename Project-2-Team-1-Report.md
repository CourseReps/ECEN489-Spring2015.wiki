##Introduction 
The goal of this project was to associate a collected MAC address with an image of its user. This was done using 4 directed Wi-Fi antennas, Facial recognition software, a ping sensor, a microcontroller to adjust antenna gain, and a server to tie everything together. Essentially, when the ping sensor detects someone is in the antenna overlap area, a message is sent to the server, which then checks if any single MAC address is detected on all 4 antennas. If there is a single MAC address detected on all 4 antennas, a signal is sent to the Facial Recognition software to take a picture. If there is not a unique MAC address detected on all 4 antennas, the gains of the antennas are adjusted to try and create said scenario. Once the signal to take a picture is sent, the Facial Recognition software captures an image, processes it, and determines if a single face is present in the image. If a single face is present, the image is sent to the server, where the MAC address and users image can now be associated. 

##RF Can-tenna  
##Server  
##Facial Recognition 

This module was designed to take pictures on the android phone based on the command from the server and do image processing. This module also sends the cropped face back to the server using FTP. The process of developing the app involved the following steps.

###Face Detection Activity
An activity was created that has the OpenCV Camera View listener implemented with it. This activity has the following overridden methods that help in capturing and processing the faces.
* `onCameraViewStarted()` method is automatically called when the camera is started. This method could be used to initialize the OpenCV dependencies.
* `onCameraFrame()` method is called whenever a new frame is generated. This method was used to do image processing on the newly created frame and detect faces. The face detection was done using the Haar-cascade classifier.
 
###Communication with the Server
 The communication between the server and OpenCV involves the following handshake messages in sequence.

* The Android device sends a JSON connect message to the server once it is ready to take commands from the Server.

     `{
     “command”: “connect”
     “deviceName”: “deviceName”
     }`

* The Server sends a `Take Picture` command to the android device to start its processing

     `{
     “command”: “takePicture”
     “timestamp”: 123456789
      }`
* The Android device sends a reply message once it has completed the processing on the image.

     `{
     “command”: “filename”
     “filename”: “deviceName_123456789”
     }`

* The Android device then sends the image to the Server using a FTP connection. 

###FTP Transfer
An FTP client was written in java that connects and transfers the generated cropped images (faces) to the local drive of the Server. This client was written as a separate AsynTask and integrated with the Facial detection Activity. 

This module was successfully interfaced with the server and was able to successfully communicate with the server and transfer the generated face images to server over FTP. 

##Microcontroller  
##Conclusion