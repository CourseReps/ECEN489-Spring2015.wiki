##INTRODUCTION  
The goal for Project 1 was to collect the MAC addresses of all devices using a network in a certain area. This data was collected by using a WIFI card in monitor mode and once the data is collected it is stored using an SQL database. Then we used this data to get an estimate of the amount of people in the area. This project was accomplished by using four different components called: “The Promiscuous Box” which is a Linux NUC in monitor mode, “R2Data” which is an Android application designed to be a data mule, “The Notorious S.V.R” which is a server where the data is stored and analyzed and then pushed to “El Cloudo” which is a Google Fusion Table that displays the data analysis. The four components of this project are in more detail in the report below.
##PROMISCUOUS BOX
##R2DATA  
The name of the android application created for project 1 is called R2Data. This purpose for this application was to be a data mule for the PB Box and The Notorious SVR. Once the PB Box created a database file, someone with R2Data installed on their android device can walk by the PB Box and connect to it via Bluetooth technology and begin to obtain a copy of the main database file via file transfer. The R2Data group decided to use a file transfer method so that the integrity of the data within the database would not be compromised. On the actual application GUI, the user can choose to obtain a database file from any one of the four PB Boxes by a drop down menu that contains the mac address of each PB Box. After choosing the correct MAC address the user needs to click the “LOAD DATA” button. This button then connects to the Bluetooth socket that is created by the PB Box. The PB Box first creates a copy of the current database and begins to transfer this copy by the byte size of the copy created. Then a file path is created so that the copied database file is then placed in the Downloads folder of the android device. For certain devices, certain files paths will not work. For example, in the earlier stages of R2Data I had the file path transfer the database file in to the Documents folder of my HTC device but the file would not transfer over. Now that the DB file has been transferred over to R2Data we will begin the process to transfer the DB file over to The Notorious SVR. The interface between R2Data and The Notorious SVR is a Client-Server connection through WIFI. The user then chooses which DB file that he or she desires to transfer. Then the IP address and Port number of The Notorious SVR need to be entered in to the text boxes so that R2Data can create a socket connection for SVR when the “Transfer” button is . Once the DB file is transferred over the SVR will send over the last Row ID of the database file that was transferred and we will store it on a background database using SQLite and Java Database Connectivity. This database contains a column for the PBID and a column for the last Row ID to keep track of the last entry of the main database that was sent to The Notorious SVR. This is so that we send the number of the last Row ID to the PB Box to make a copy of only the new entries of the main database. Then the process can start over to send more data base files from multiple PB Boxes.
##NOTORIOUS S.V.R
The purpose of the Notorious Server is to 
* Receive Sqlite database files collected by the R2Data mule and merge them into a single Master Sqlite database.  
* Perform a duplicate check to ensure that there are no duplicates with same Timestamp, MacAddress and PBID in the Master database file.  
* Perform windowing on the Master database to determine the number of unique MacAddress over the window length, for each PBID.   
* Estimate the number of people at a particular time point from the number of unique MacAddress at that time using the linear relationship estimated by the Least Squares Method.  

[The program for the Notorious Server can be found here ](https://github.com/CourseReps/ECEN489-Spring2015/tree/master/Students/epranaykumar/Project1/NotoriousServer)  

To achieve above, we used two threads in the notorious server namely 1. **MuleData thread** for receiveing the Sqlite database files and 2. **Merge window thread** for performing duplicate checking, merging, windowing and estimating the number of people. The implementation of these threads involves the following steps. 

#### Interface  
The interface used for receiving the files between the R2Data mule and Notorious server was a **file transferring interface over a wifi socket**.
####Duplicates Checking
Requirement for duplicates checking and the syntax for how its performed
####Merging
####Windowing
why its performed & how to determine window length 
write the basic syntax
####Linear Estimator
##EL CLOUDO
##CONCLUSION