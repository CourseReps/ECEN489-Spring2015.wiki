# Project 1 Overview
The goal of this project is to sniff use a WiFi card in monitor mode to sniff wireless frames traveling over the air.  The number of MAC addresses seen by the card are recorded and logged over time in an SQL database.  Due to the secure nature of the TAMU network, the frames are encrypted and their content cannot be read by the wireless sniffer -- only the local MAC addresses.

This project is accomplished through the use of four layers: a Linux WiFi sniffing box (The Promiscuous Box), an Android data mule (R2Data), a server where the information is stored and analyzed (The Notorious S.V.R.), and a Google fusion table where the information will be displayed (El Cloudo).

In-depth description of each layer can be found below.  The project goals wiki page that was used for the development of the project can be found here:  [Project 1 Team 2 Wiki Page](https://github.com/CourseReps/ECEN489-Spring2015/wiki/Project-1-Team-2)

## The Promiscuous Box
The PB performs the wireless sniffing operation and stores the information in an SQL database.  This subsystem is made up of three components:

### WiFi Sniffer
This component performs the wireless sniffing operation using the PCAP library to collect the WiFi frames as they are picked up by the wireless card.  The MAC addresses are stripped from the frame header and dumped into a CSV file.  [The code for this program can be found here.](https://github.com/CourseReps/ECEN489-Spring2015/tree/master/Project1/Team2/PromiscuousBox)  The CSV file contains timestamp information, source, and destination MAC addresses.

### Database Parser
This component reads in the CSV file and puts relevant information into an SQL database.  The MAC sniffing is broken down to a resolution of one second.  For every second that passes (determined by the sniffed timestamp, rounded down), all duplicate MAC addresses are removed and inserted into the database file.  The DB file contains timestamp and MAC fields.  Source and destination information is dropped as it is not important information.

### Bluetooth Communications
This component takes the DB file, makes a copy of it, and sends it off to the R2Data layer.  The details of this transaction are handled in that section.

## R2Data

## The Notorious S.V.R

## El Cloudo

