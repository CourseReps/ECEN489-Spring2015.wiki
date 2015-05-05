# Project 3: ScoutOut

## Physical Devices and Virtualization

Team Members:
* Kevin Wilkens  

### Function  

This division is responsible for initial setup of the physical and virtual server containing the back-end for our product.  This involves setting up a reliable security firewall that can be easily implemented and will allow users access to app information, and will allow any other division who is responsible for software implemented on the server to have access to their respective software through a secure channel.  

After initial setup, the responsibilities of this division shifts to maintaining the security and integrity of the server, while assisting the any other division needing assistance with work they are responsible for on the physical or virtual servers.

## Networking and Server-Client Architecture

Team Members:
* Joshua Cano
* Rong Liu
* Pranay Eedara
* Anudeep Tungala

## Data Integrity and Information Management

#### Team Members
* Ian DeGroot

#### Overview

The primary goal of the data integrity and information team is to define the format of the data that is sent between the clients and the server. This was accomplished by defining the library used, deciding what messages should be sent, and writing java code to wrap and unwrap the messages.

#### Library
 
JSON messages were chosen to contain the information being sent across the network because it is easy to wrap and unwrap, while still containing
enough information for all of the messages being passed. The JSON.Simple library is used by this application.

#### Messages

After defining the library used, the messages that are passed were defined. After many discussions with members from different teams six different client messages,
along with their responses by the server, were decided upon. These messages are: Login, Logout, Add Friends,  Add Check In, Get Recent Friends, and Get Recent Locations. 
These messages, along with the responses, can be found in their JSON formatting [here](https://github.com/CourseReps/ECEN489-Spring2015/blob/master/Project3/JSONMessages.md). 

#### Java Wrapping/Unwrapping

Using these set messages, java code was written for the wrapping and unwrapping of each of these JSON messages. The code is found [here]
(https://github.com/CourseReps/ECEN489-Spring2015/tree/master/Students/iandegroot/Project3JSONInterface). This is used to generate JSON objects
on the client side, and to unwrap these same JSON objects on the server so that the data can be accessed. It is also utilized for server-to-client messages. 

## Database Engine and Storage

Team Members:
* Evelyn Cifuentes
* Mandel Oats

## Security and Authentication

Team Members:
* Trevor Dennis
* Nagaraj Janakiraman

## Account Managment and Administration

Team Members:
* Randy Neal

## Special Projects

Team Members:
* George Sullivan
* Jeffery Jensen
* Hong Pan

## Business and Finance

Team Members:
* Blade Roybal
* Yajie Zeng

## Public Relations and Web Presence

Team Members:
* Benito Ramirez Jr.