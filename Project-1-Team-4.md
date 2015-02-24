# Project 1

## Team Members
* Blade Roybal - Promiscuous Box
* Randy Neal - R2Data
* Ian DeGroot - The Notorious S.V.R
* Nagaraj Janakiraman - el Cloudo

## Critical Needs

**Promiscuous Box**
* Turn card into promiscuous mode and detect/read MAC addresses - complete
* Store MAC addresses in database - complete
* Push data to android phone 

**R2Data**
* Get data from PB using Bluetooth - Transferring .db file via bluetooth from PB to R2Data successful. 23Feb15
* Give data to The Notorious S.V.R using WIFI

**The Notorious S.V.R**
* Get data from R2Data using WIFI - Have successfully transferred .db file over socket from java client to Not. SVR, will port over to Android.

**el Cloudo**
* Get data from The Notorious S.V.R - 
* Display processed data using Fusion Tables

## Deliverables

**Promiscuous Box**

M - Read MAC addresses & Load data into database- Complete

W - Improve parsing to filter results to remove duplicate MAC addresses

F - Interface with android

**R2Data**

M - Collect database file from PB - Complete

W - (Ahead of curve) Transfer database from the local file to Notorious S.V.R

F -

**The Notorious S.V.R**

M - Create simple server - Complete

That server listens for R2Data. 

W - Interface with droid

**RESOLVE: Are we pushing a serialized object or DB file?**

F - Interface with el Cloudo

**el Cloudo**

M - Get access to fusion tables using OAuth2 and push data to Cloud - Complete

W - Data visualization in fusion tables

Update: Perform Windowing and linear estimate of users in area based on number of MAC addresses in an area
with respect to the number of actual people there.

F - Interface with Notorious S.V.R and demo a complete working prototype