## Team Members
* El Cloudo: Rong Liu, liur180855
* Notorious SVR.: Joshua Anthony Cano, jacano23
* R2Data: Anudeep Tungala, nranudeep1990
* Promiscuous Box: George Francis Sullivan, I-Love-Github

## Project Goals
### Promiscuous Box
The program in this directory will use the PCAP library to access the wireless card directly and pull MAC data from Ethernet frames flying through the air. It outputs the information into a SQLite database and creates a new database every so many entries (default: every 100,000 frames). The intention is that a second Java program will come in behind it every so often and parse the files/populate an SQLite database.

### R2DATA MULE
Create an interface between the PB and an Android App using Bluetooth, where incoming data with a root table and a primary table (w/ time stamps and MAC addresses) will be gathered and stored in a Sqlite database and then send it to the Linux server.

### The Notorious S.V.R
Will continuously retrieve Sqlite database files from the R2Data application through a socket over a WiFi connection. Everything collected from the app will be stored in a single Sqlite database local to the server's computer. Lastly, the server will ensure that there is no duplicate data being stored in the .db file.

### El Cloudo
The data collected in the server's database file will be represented using Fusion Tables.

## Deliverables:
### Promiscuous Box: George Francis Sullivan

| Date          | Deliverable   | Met?|
| ------------- |:-------------:|:---:|
| February 23   | Set wifi card to monitor mode and sniff, sort, and store MACs in a DB  |Y|
| February 25   | PB needs to sort out user MAC addresses and remove access point MACs while sorting DB |Y|
| February 27   |               |       |

| Date          | Deliverable   | Met?|
| ------------- |:-------------:|:---:|
| February 23   | Define an interface to push data from PB to R2Data.         |Y|
| February 25   | Have R2D receive database files over bluetooth              | |
| February 27   |               |     |

### The Notorious S.V.R.
| Date          | Deliverable   | Met?|
| ------------- |:-------------:|:---:|
| February 23   | Collect data over wifi and store data in a local SQLite database.  |Y|
| February 25   | Delete duplicates of database entries              |     |
| February 27   |               |     |

### Fusion Tables
### The Notorious S.V.R.
| Date          | Deliverable   | Met?|
| ------------- |:-------------:|:---:|
| February 23   | Get Oath working  |N|
| February 25   | Get Oath working  | |
| February 27   |               |     |

* Monday - Get Oath working Status: Deliverable not reached
* Wednesday - Get Oath working
* Friday