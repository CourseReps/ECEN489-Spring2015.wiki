# Android Services

Android services are background processes.  They are designed to handle long-term or continuous operations that would cause the user interface to hang (the primary activity thread is also the UI thread).  They can be 

## Lifecycle

Services can run persistently or as one-shot functions.  They can interact with no activities/classes, or they can talk to several at a time.  This makes their lifecycle and implementation more complicated.  Here are some flowcharts that represent three possible service lifecycles:

### 1: Activity calls startService()
![](http://www.redcylindersoftware.com/489/services1.png)

### 2: Activity calls bindService()
![](http://www.redcylindersoftware.com/489/services2.png)

### 3: Activity calls startService(), then binds to the service with bindService()
![](http://www.redcylindersoftware.com/489/services3.png)

## Communication

Two ways of communicating with services are through Intents and Messages -- this tutorial will not cover these methods, but they are well documented in the Android API.
