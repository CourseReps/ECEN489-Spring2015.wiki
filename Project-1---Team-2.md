Credit where credit is due: this wiki format was gratuitously stolen from Team 1

# Project Scope
Promiscuous Box: 
* Turn network card on promiscuous mode
* Create database for communicating with android database

R2Data:
* Define interface between Promiscuous box and device
* Store data from box into local android database

Notorious S.V.R.:
* Transfers data from android device (R2Data) to server SQL database
* Vote on whether local server (Nuk box) or static IP server should be used
* Define interface between device and server

El Cloudo:
* Solve OAuth authentication issues

# Project Deliverables
Promiscuous Box (George): Set wifi card to monitor mode and detect MAC addresses.  

R2Data (Anudeep): Define an interface to push data from PB to R2Data.  

Notorious S.V.R.(Joshua): R2Data sent to TNS probably over wifi.  Store data in a local SQLite database.  

El Cloudo (Rong): Resolve OAuth issue with the fusion tables.  

### Update 2/23/15
Promiscuous Box (George): PB can sniff, sort, and store MACs in a DB.  

R2Data (Anudeep): R2D receives database file over bluetooth.  

Notorious S.V.R.(Joshua): Make server able to receive database file from android device.  

El Cloudo (Rong): Continue resolving OAuth issue with the fusion tables.  

### Update 2/25/15
Promiscuous Box (George): PB can sort out user MAC addresses and remove access point MACs while sorting DB.
  
R2Data (Anudeep): Tried implementing the interface PB as a server and Android as client. Able to make connection, but facing problems in ServerHandler implementation for Obex. Server not responding for client request to get data.  

Notorious S.V.R.(Joshua):  

El Cloudo (Rong):  OAuth is done. Currently looking at putting db file into fusion table.


### Update 2/27/15
Promiscuous Box (George):  

R2Data (Anudeep):  

Notorious S.V.R.(Joshua):  

El Cloudo (Rong): 