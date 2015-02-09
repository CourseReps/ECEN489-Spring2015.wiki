# Android Architecture

As Android developers, it is important to have at least a basic understanding of the structure of the Android operating system. This understanding can help you find your way through the many layers of code that are available to you through the Android Open Source Project source tree.  This tutorial will include a brief summary of the main layers of the architecture along with a few examples of where you may see elements of each layer implemented.


# Android Architecture Layers
There are five main layers of building blocks that make up the Android operating system.
![Image](http://www.alliance-rom.com/attachments/android-system-architecture-jpg.9989/)

## Linux Kernel
The base layer is the Linux Kernel. The whole Android OS is built on top of the Linux Kernel with some further architectural changes.  Based on Linux version 2.6, the kernel provides preemptive multitasking, low-level core system services such as memory, process and power management in addition to providing a network stack and all of the necessary device drivers for hardware such as the device display, Wi-Fi, Bluetooth, audio, etc.

The Linux kernel also acts as an abstraction layer between the hardware and other software layers.  
Also, since the Android operating system is built on such a popular and trustworthy foundation, the programming Android to variety of different devices is now a relatively painless task.

## Libraries

The next layer is Android’s native libraries. It is this layer that enables the device to handle different types of data to send through the Linux Kernel to command the hardware to perform specific functions****. 

**android.opengl** – A Java interface to the OpenGL ES 3D graphics rendering API.

**android.os** – Provides applications with access to standard operating system services including messages, system services and inter-process communication.

**android.media** – Provides classes to enable playback of audio and video.

**android.net** – A set of APIs providing access to the network stack. Includes android.net.wifi, which provides access to the device’s wireless stack.

**android.provider** – A set of convenience classes that provide access to standard Android content provider databases such as those maintained by the calendar and contact applications.

**android.text** – Used to render and manipulate text on a device display.

**android.util** – A set of utility classes for performing tasks such as string and number conversion, XML handling and date and time manipulation.

Some of the important native libraries include the following:

WebKit: It is the browser engine used to display HTML content

OpenGL: Used to render 2D or 3D graphics content to the screen

### Android Runtime
Android Runtime consists of Dalvik Virtual machine and Core Java libraries.

Dalvik Virtual Machine

It is a type of JVM used in android devices to run apps and is optimized for low processing power and low memory environments. Unlike the JVM, the Dalvik Virtual Machine doesn’t run .class files, instead it runs .dex files. .dex files are built from .class file at the time of compilation and provides hifger efficiency in low resource environments. The Dalvik VM allows multiple instance of Virtual machine to be created simultaneously providing security, isolation, memory management and threading support. It is developed by Dan Bornstein of Google.

Core Java Libraries
These are different from Java SE and Java ME libraries. However these libraries provides most of the functionalities defined in the Java SE libraries.

### Application Framework
These are the blocks that our applications directly interacts with. These programs manage the basic functions of phone like resource management, voice call management etc. As a developer, you just consider these are some basic tools with which we are building our applications.

Important blocks of Application framework are:

Activity Manager: Manages the activity life cycle of applications

Content Providers: Manage the data sharing between applications

Telephony Manager: Manages all voice calls. We use telephony manager if we want to access voice calls in our application.

Location Manager: Location management, using GPS or cell tower

Resource Manager: Manage the various types of resources we use in our Application

### Applications
Applications are the top layer in the Android architecture and this is where our applications are gonna fit. Several standard applications comes pre-installed with every device, such as:

SMS client app
Dialer
Web browser
Contact manager
As a developer we are able to write an app which replace any existing system app. That is, you are not limited in accessing any particular feature. You are practically limitless and can whatever you want to do with the android (as long as the users of your app permits it). Thus Android is opening endless opportunities to the developer.


http://developer.android.com/samples/index.html

## Sources and Further Reading
https://source.android.com/devices/#
http://www.techotopia.com/index.php/An_Overview_of_the_Android_Architecture