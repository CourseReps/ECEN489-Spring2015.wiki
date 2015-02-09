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
                 

* Sensor: 
* SensorEvent: Sensor readings are represented as instances of the `SensorEvent` class. The data this class holds depends on the specific kind of sensor that generated the reading but will include the sensor type, time stamp, accuracy, measurement data associated with that new reading.
* SensorEventInterface: If an Application wants to receive information from a sensor, then it will have to implement a sensor event listener. This interface defines Call back methods: `OnAccuracyChanged` method and `onSensorChanged`method that are invoked when accuracy of a sensor changes or when the sensor has a new reading resp.

In order for an application to use sensors, it needs to follow certain steps:  
<To understand the framwith an example application that collects raw sensor data from the accelerometer>.
Sensor manager is the system service that manages sensors. Applications get a reference to the sensor manger by calling `getSystemService` method by passing the argument CONTEXT.SENSOR_SERVICE
Sensor type constants. Some examples
If an Application wants to receive information from a sensor. then it will have to implement a sensor event listener.
This interface defines Call back methods that are invoked when 
Accuracy of a sensor changes Android calls the OnAccuracyChanged method passing in the sensor that changed and passing in the new accuracy
When the sensor has a new reading, the onSensorChanged method is called passing in the sensor event corresponding to the new reading 

Before your application can receive sensor events however it will need to register a sensor event listener and you will also need to unregister the listener in order to save the battery power
To register a sensoreventlistener for a given sensor, you call the registerListener method by passing in sensorEventListener that will be called back to for the sensor you want to listen to and the rate at which you want the sensor to be polled
To unregister a sensoreventlistener 

Sensor readings are represented as instances of the SensorEvent class. The data this class holds ofcourse depends on the specific kind of sensor that generated the reading. But will include the sensor type, time stamp, accuracy, measurement data associated with that new reading.
In order to make the sense of the data you will need to know how measurements are interpreted for the specific sensor. For instance, many sensor use a 3 dimensional coordinate system.
   
