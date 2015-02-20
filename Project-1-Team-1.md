# Project Scope
Promiscuous Box: 
* Turn network card on promiscuous mode
* Create database for communicating with android database

R2Data:
* Define interface between Promiscuous box and device
* Store data from box into local android database

Server:
* Transfers data from android device (R2Data) to server SQL database
* Vote on whether local server (Nuk box) or static IP server should be used
* Define interface between device and server

Fusion Table:
* Solve OAuth authentication issues

## Project Deliverables
### 2/23/15
Promiscuous Box (Mandel): Process and attempt to parse dumped data from wireless card. 

R2Data (Benito): Collaborate and define interface between PB and R2Data. Investigate database design and format. 

Server (Pranay): Create prototype java server that uses SQL database to interface with R2Data.

Fusion Table (Trevor): Investigate OAuth authentication and interfacing the fusion table from the server.
