#SQLite Introduction
SQLite is a software library that implements a self-contained, serverless, zero-configuration, transactional SQL database engine. SQLite is the most widely deployed SQL database engine in the world. The source code for SQLite is in the public domain.

##Advantages: 
* No server needed, easy to transfer
* Usually used to mobile device

##Basic command
* create a database 
>sqlite3 database.db

* create tables
>create table student(ID, name varchar(20), Major varchar(10));

* edit entries
>insert into student values(101, 'Stephanie', 'EE');
>insert into student values(102, 'Henry', 'ME');
>insert into student values(103, 'John', 'CE');

* Display the table
>select * from student;    

* Delete entries
>

#Data Types