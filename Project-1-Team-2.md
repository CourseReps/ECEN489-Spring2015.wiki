## Team Members
* El Cloudo: Rong Liu, liur180855
* Notorious SVR.: Joshua Anthony Cano, jacano23
* R2Data: Anudeep Tungala, nranudeep1990
* Promiscuous Box: George Francis Sullivan, I-Love-Github

## Project Goals
### Promiscuous Box
The program in this directory will use the PCAP library to access the wireless card directly and pull MAC data from Ethernet frames flying through the air. It outputs the information into a SQLite database and creates a new database every so many entries (default: every 100,000 frames). The intention is that a second Java program will come in behind it every so often and parse the files/populate an SQLite database.

### R2DATA MULE

### The Notorious S.V.R
Will continuously retrieve Sqlite database files from the R2Data application through a socket over a WiFi connection. Everything collected from the app will be stored in a single Sqlite database local to the server's computer. Lastly, the server will ensure that there isn't duplicate data being stored in the .db file.
### El Cloudo
The data collected in the server's database file will be represented using Fusion Tables.
## Deliverables:
### Promiscuous Box
* Monday- Turn WiFi card into promiscuous mode, detect MAC addresses and timestamps.
* Wednesday - Clean up your act, possible shared memory implementation with Hong, agree with interface with R2Data teams.
* Friday

### R2Data Mule
* Monday
* Wednesday
* Friday

### The Notorious S.V.R.
* Monday
* Wednesday
* Friday

### Fusion Tables
* Monday - Get Oath working Status: Deliverable not reached
* Wednesday - Get Oath working
* Friday
Building a database, shared memory implementation with Hong, agree with interface with other Teams.

Joshua:
Delete duplicates of database entries

Rong:
Failure to deliver ____, will work on Wednesday.