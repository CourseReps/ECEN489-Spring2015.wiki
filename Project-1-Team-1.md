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
Promiscuous Box (Mandel): Implement promiscuous mode on wireless card. Be able to detect MAC addresses on a connected network.

R2Data (Benito): Investigate database design and format. Determine columns and what types of data the database will hold.

Server (Pranay): Create prototype java server that handles JSON objects.

Fusion Table (Trevor): Investigate OAuth authentication and interfacing the fusion table from the server.
