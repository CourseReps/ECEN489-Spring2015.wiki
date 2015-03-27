##Introduction
The goal of this project is to utilize directional antennas to read mac addresses within a more focused, controlled location, and to match the captured address to a person’s face.  Doing this can not only give a more accurate estimate of an area’s population, but it can also track the number of times a single person walks through the area within a chosen time period by matching their device’s mac address to their face.  

This project will be build on top of Project 1 using statistics/ analytics of MACs. Four sensing stations will be set up to focus on a central area. When a MAC address is sensed in this overlapped area, a picture will be taken using a camera next to an attention-getter, namely a TV. This system will try to link a person to the mac address and possibly the image.



##OpenCV Face Detection - Android Device


![image](http://mymobilerobots.com/myblog/wp-content/uploads/2013/02/tutorial-opencv-2-4-3-face-tracking-detection-video-capture-console-using-vs-2010-c.png)  


For Team 2, the OpenCV portion of the project involved using an android device to process commands from the server, utilize the camera on the device to recognize a person’s face and then take a picture of that person.  After taking the person’s picture, the android device will send the picture back to the server for it to be processed and matched with a mac address corresponding to that person.   

There are a number of steps involved with implementing this process, including creating an Android app that utilizes OpenCV to recognize faces, implementing a system that triggers that app to capture an image after recognizing a face, followed by implementing the communications process between the server and the android device.  The final steps are integrating these three main steps into a working section of the final overall project.  
###Recognize Faces in OpenCV   

###Android/Server Communications



