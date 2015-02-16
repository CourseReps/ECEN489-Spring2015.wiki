# Google Fusion Tables
## Introduction
Google Fusion Tables are part of an experimental tool set created by Google to gather and visualize data. They are powered by a online interface that provides a rich feature set to viewing and analyzing data in a whole new way. Fusion Tables are also easily shared with others for viewing or collaboration. Fusion Tables can be used to create many simple graphical representations of collected data such as pie charts, bar charts and line graphs. Aside from conventional representations of data, they can also be used to create interactive visualizations such as dynamically plotting data on a map using geographical coordinates.  

## Interacting with Fusion Tables Using the Web Interface
Perhaps the simplest way to interact with Google Fusion Tables is using the online web interface. From this interface it's possible to perform a range of operations such as creating, editing, and viewing entries in the table. The web interface also supports uploading spreadsheet files, such as XLS or CSV data, to quickly import into a Fusion Table. The web interface is useful if you want to link the Fusion Tables application to your Google Drive cloud storage account from which you can easily manage your Fusion Tables and import spreadsheets from applications like Microsoft Excel.

The web interface is also useful when you want to put the Fusion Table to work to visualize your data. From the web interface you can quickly get an overview of the data in your table similar to how a spreadsheet would look. If any online assets are included in the table, such as links to a picture, those will be automatically rendered inline with the data. Provided the appropriate types of data are included in the table, the web interface also allows the user to visualize the data in a number of ways like creating a map using latitude and longitude coordinates or generating a heat map that represents the density of data from the table.

## Interacting with Fusion Tables Programmatically 
Google also allows users to interact with and manipulate Fusion Tables using the Fusion Tables API. The user can use the API to perform all the functions available under the web interface by using HTTP requests. Requests to the Fusion Tables API for public data must be accompanied by an identifier, which can be an API key or an access token. An API key identifies your project and provides public access to a table when the key is used in a request. Once the key is obtained, your application can append the query parameter `key=yourAPIKey` to all request URLs.

Requests to a Fusion Table are performed using RESTful syntax or SQL statements. The REST or SQL keywords used for a specific command are appended to a URI (Unique Resource Identifier) specified in the Fusion Tables API. The HTTP request must also contain the `tableId` which is the unique identifier for a specific table in a Fusion Table. This identifier can be obtained in several ways including the web application. It is simply an encrypted string value that is used to reference a specific table. 

Table structure, column, style, and template data is handled using RESTful HTTP requests while row data is handled using SQL queries. REST HTTP requests return data as JSON data structures while SQL HTTP requests can return data in either CSV or JSON formats. The URI format used with REST HTTP verbs may look something like:  
`https://www.googleapis.com/fusiontables/v2/tables/tableId/columns`  
while the format used with SQL statements may look something like:  
`https://www.googleapis.com/fusiontables/v2/query?sql=query`

****************************************************************

Data can be added, edited, or removed from a table by using what are essentially SQL statements that are embedded in HTTP requests. The HTTP request consists of the URL of the  For example, a simple SELECT command to view specific data from the table would be formatted as follows:


https://www.googleapis.com/fusiontables/v2/query?sql=SELECT  <column_spec> FROM <table_id>

SELECT ROWID, Product, Inventory FROM 1KxVV0wQXhxhMScSDuqr-0Ebf0YEt4m4xzVplKd4


Requests to the Fusion Tables API for public data must be accompanied by an identifier, such as an API key



The Fusion Tables API allows you to use HTTP requests to programmatically to perform these tasks, which are also available in the Fusion Tables web application:
Table structure, metadata, and visualization settings are represented as JSON data structures accessible through RESTful HTTP requests. Row data is handled using a subset of SQL statements sent as HTTP requests, and can be retrieved in either CSV or JSON formats.





## Useful Links
Getting started: https://developers.google.com/fusiontables/docs/v2/getting_started  
Using the API: https://developers.google.com/fusiontables/docs/v2/using  
SQL Queries: https://developers.google.com/fusiontables/docs/v2/sql-reference  
API Client library for Java: https://developers.google.com/api-client-library/java/apis/fusiontables/v1