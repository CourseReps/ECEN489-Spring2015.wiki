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

El Cloud:
* Solve OAuth authentication issues

### Interface Between Modules

#### Interface Between R2data and Notorious server


# Project Deliverables
## 2/23/15 
**DONE** Promiscuous Box (Mandel): Process and attempt to parse dumped data from wireless card. 

R2Data (Benito): Collaborate and define interface between PB and R2Data. Investigate database design and format. 

Notorious S.V.R.(Pranay): Create prototype java server that uses SQL database to interface with R2Data.

**DONE** El Cloud (Trevor): Investigate OAuth authentication and have an authentication procedure working.

### Progress Update
Promiscuous Box (Mandel): Progress made monitoring client mac addresses on network. Wrote script and parser that utilizes hashmaps to find and track users on the network.

R2Data (Benito): Still working.

Notorious S.V.R.(Pranay): Defined database layout.

El Cloud (Trevor): Created working java code that can manipulate a Fusion Table.

##2/25/15
Promiscuous Box (Mandel): 

R2Data (Benito): 

Notorious S.V.R. (Pranay): Define serializable object on wiki. Ensure other groups are using same object. 

El Cloud (Trevor): Update Google Fusion Table wiki page. Demonstrate working code to class.