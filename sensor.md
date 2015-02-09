#SENSOR MANAGER

##Sensors Overview
Android devices have a wide variety of sensors that can capture measurements about the device and its environment. There are three broad categories of sensors supported by the Android platform:  
1. Motion sensors: These sensors measure acceleration forces and rotational forces along three axes. This category includes accelerometers, gravity sensors and gyroscope sensors  
2. Environmental sensors: These sensors measure various environmental parameters, such as pressure and illumination.  
3. Position sensors: These sensors measure the physical position of a device. This category includes orientation sensors and magnetometers.  

[To know more about the sensortypes supported by the Android platform click on this link](http://developer.android.com/guide/topics/sensors/sensors_overview.html). This tutorial is about how to acquire raw sensor data from the physical sensors in our applications.

## Sensor Framework

To integrate sensors in our application, we require three classes and one interface from the android.hardware package:  
<*>SensorManager  
*Sensor  
*SensorEvent  
*SensorEventInterface
