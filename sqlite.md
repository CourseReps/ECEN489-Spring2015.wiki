#SQLite Introduction
SQLite is a software library that implements a self-contained, serverless, zero-configuration, transactional SQL database engine. SQLite is the most widely deployed SQL database engine in the world. The source code for SQLite is in the public domain.

##Advantages: 
* No server needed, easy to transfer
* Usually used to mobile device

##Basic command([SQLite Syntax](http://www.sqlite.org/lang.html))
* create a database 
>sqlite3 database.db

* create tables
>create table student(ID, name varchar(20), Major varchar(10));

* edit entries
>insert into student values(101, 'Stephanie', 'EE');

* Display the table
>select * from student;    

* Delete entries
>DELETE FROM student WHERE ID=101;

*  AUTOINCREMENT field(integer primary key)
>CREATE TABLE t1(
  a INTEGER PRIMARY KEY,
  b INTEGER
);
>INSERT INTO t1 VALUES(NULL,123);


#Data Types supported 
SQLite uses dynamic typing. Content can be stored as INTEGER, REAL, TEXT, BLOB, or as NULL.

#