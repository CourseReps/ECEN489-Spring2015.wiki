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