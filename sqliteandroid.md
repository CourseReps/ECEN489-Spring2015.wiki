##SQLite in Android
SQLite is embedded into every Android device. Using an SQLite database in Android does not require a setup procedure or administration of the database.

You only have to define the SQL statements for creating and updating the database. Afterwards the database is automatically managed for you by the Android platform.

Access to an SQLite database involves accessing the file system. This can be slow. Therefore it is recommended to perform database operations asynchronously.

If your application creates a database, this database is by default saved in the directory
>DATA/data/APP_NAME/databases/FILENAME

The parts of the above directory are constructed based on the following rules. DATA is the path which the Environment.getDataDirectory() method returns. APP_NAME is your application name. FILENAME is the name you specify in your application code for the database.

##SQLite architecture
### Packages

>android.database

 contains all necessary classes for working with databases.

>android.database.sqlite

 contains the SQLite specific classe.

### Creating and updating database with SQLiteOpenHelper
1. what is SQLiteOpenHelper? 

A helper class to manage database creation and version management.

To create and upgrade a database in your Android application you create a subclass of the > SQLiteOpenHelper class. In the constructor of your subclass you call the super() method of SQLiteOpenHelper, specifying the database name and the current database version.
