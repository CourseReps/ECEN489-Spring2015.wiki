#SENSOR MANAGER

##Sensors Overview
Android devices have a wide variety of sensors that can capture measurements about the device and its environment. There are three broad categories of sensors supported by the Android platform:  
1. Motion sensors: These sensors measure acceleration forces and rotational forces along three axes. This    
   category includes accelerometers, gravity sensors and gyroscope sensors  
2. Environmental sensors: These sensors measure various environmental parameters, such as pressure and 
   illumination.  
3. Position sensors: These sensors measure the physical position of a device. This category includes orientation  
   sensors and magnetometers.  

[To know more about the sensortypes supported by the Android platform click on this link](http://developer.android.com/guide/topics/sensors/sensors_overview.html). This tutorial is about how to acquire raw sensor data from the physical sensors in our applications.

## Sensor Framework

To integrate sensors in our application, we require three classes and one interface from the android.hardware package:  
* SensorManager: It's the system service that manages sensors. Applications get a reference to the sensor manager by calling `getSystemService` method by passing the argument `CONTEXT.SENSOR_SERVICE`. For example,
                 

* Sensor:  This class creates an instance of a specific sensor. It provides various methods that determine a sensor's capabilities like `getResolution(),getMaximumRange(),getPower(), getVendor(), getVersion()`.These methods are generally used to determine the data interpretation algorithms that are applied on the raw sensor data.  

* SensorEvent: Sensor readings are represented as instances of the `SensorEvent` class. The data this class holds depends on the specific kind of sensor that generated the reading but will include the sensor type, time stamp, accuracy, measurement data associated with that new reading.  

* SensorEventListener: If an Application wants to receive information from a sensor, then it will have to implement a sensor event listener. This interface defines Call back methods: `OnAccuracyChanged` method and `onSensorChanged`method that are invoked when accuracy of a sensor changes or when the sensor has a new reading resp.

In order for an application to use sensors, it needs to follow certain steps:  


   

