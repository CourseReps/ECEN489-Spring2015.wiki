# Project 2
## Team Members
* Yajie Zeng, yjzeng8833 - Server
* Rong Liu, liur180855 - RF Antenna
* Anudeep Tungala, nranudeep1990 - Facial Recognition 
* Randy Allen Neal, gmnealusn - Micro Controller

[Report Wiki page](https://github.com/CourseReps/ECEN489-Spring2015/wiki/Project-2-Team-3-Report)

## Critical Needs

**Server**
* 

**The Notorious S.V.R**
* 

**Facial Recognition**
* 

**Micro Controller**    
      "Teensy Board"
* The goal of the micro controller in our project is to detect the target in our RF zone and send a signal to the server via a Java program which will be used to activate the cameras.
* To physically detect the target, we will be using a sonar (ping) sensor that is directed toward the RF zone, and based on the distance to the zone, we will then be able to better isolate the target from any other people in the area.
* Once detected, the Teensy board will send a signal to the Java program with the distance to the target, which the Java program will use to generate the activation signal.

     ***Update***
    - The Ping Sensor is somewhat unreliable, it will only detect sometimes and the focal point is difficult to       locate.
    - Therefore, I have successfully built and tested a pressure switch that interfaces with the Teensy board.
    - The floor switch can be hidden under rug or floor mat and requires about 5-10 pounds to activate.
    - I plan to use this in conjunction with the Ping Sensor to reduce errors in detecting the target.

###Progress

**Server**
* 

**The Notorious S.V.R**
* 

**Facial Recognition**
* 

**Micro Controller**    
- Completed ping sensor circuit and program (Complete 11 Mar 15).
- Built pressure plate and tested in conjunction with the ping sensor (Complete 23 Mar 15).
- Write Java program to interface the Teensy board circuit with the server (25 Mar 15).

