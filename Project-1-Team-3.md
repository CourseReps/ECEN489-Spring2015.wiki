#Project 1
##Team Members
* Hong Pan, [hongpan0507](https://github.com/hongpan0507) | PromiscuousBox 
* Yajie Zeng, [yjzeng8833](https://github.com/yjzeng8833) | R2Data
* Kevin Christopher Wilkens, [kevinwilkens22](https://github.com/kevinwilkens22) | The Notorious S.E.R.V.E.R.
* Evelyn Susanah Cifuentes, [cifuentesevelyn](https://github.com/cifuentesevelyn) | elCloudo

##Critical Needs

###Sensor Box (PB)

**Module Lead: Hong**

Next, we need to solve problems with connecting devices and sharing content via bluetooth, and in the meantime explore options with wifi connection and data transfer to the mule.

### Android Mule (R2Data)

**Module Lead: Yajie**

Collaborate with PB team lead to find a suitable interface for collecting data from the PB.  Have an Android app that is able to receive data from the PB and store it into a local SQLite database.

Wednesday:  Agree on a suitable transfer method from PB to R2Data with other teams.

###Linux Server (The Notorious S.V.R.)

**Module Lead: Kevin**

This program will read SQLite database files from R2Data, write the data from these files into a single database local to the server computer, and will run a check to ensure that no duplicate data is written into the server database file.

### Fusion Tables (El Cloudo)

**Module Lead: Evelyn**

Write data to Fusion tables using Java.

##Deliverables

###Sensor Box (PB)

*Monday 2/23/2014 Deliverables:* Present MAC address data read by the network card in monitor mode.  Also filter some MAC addresses.

Status:Network card is reading addresses, and parsing out duplicate mac addresses.  

For Wednesday: Knock readings down to a 1 second interval.  Store and organize MAC Addresses in SQLite database.

###Android Mule (R2DATA)

*Monday 2/23/2014 Deliverables:* Get interface between PB and R2Data. 
Status: We have an Android prototype that will send a .db file created by the Android device to a Java server.  Need to coordinate with other teams to get a common transfer method from PB to R2Data.

###Linux Server (Notorious SVR)

*Monday 2/23/2014 Deliverables:* Present a server program that will read a SQLite database file from an Android device into a SQLite database into the Linux Server.

2/23/2014 Status: We have a server program in Java that will read a .db file from R2Data and name it with a timestamp to distinguish it from other .db files read from R2Data.  

Wednesday:  Synchronize with other teams to get a common interface between R2Data and Server.  Implement one of the interfaces and organize data into a single, organized database.

Status:  It has been established that we will be reading database from the Android device.  The databases will be named with a timestamp based on when R2Data pulled the data from the PB, and the SVR will parse the databases received from R2Data into a single organized database. There will be two tables in each .db file received from R2Data, one table will include only the PBID of the box that the data is pulled from, and the other table will include the MAC address and date/time stamp info. The final SQLite database on the SVR will have 3 columns, one column with date/time stamp, one column with the MAC address, and another column with a PBID that tells which promiscuous box the date, time, and MAC address came from.

###Fusion Tables (El Cloud)

*Monday 2/23/2014 Deliverables:* Oauth (work on as a group)
Status: in Progress

Wednesday:  Get Oath working.