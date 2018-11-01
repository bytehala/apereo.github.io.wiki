1. Download and extract HSQL
2. Go to HSQL_HOME/data and create the file server.properties with the  following contents:
````
server.database.0=file:hsqldb/casdb
server.dbname.0=xdb
````
3. Still inside the data directory, run the following command in Terminal:
`java -classpath ../lib/hsqldb.jar org.hsqldb.server.Server
4. After it generates the database, run it again with more parameters:
`java -classpath ../lib/hsqldb.jar org.hsqldb.server.Server --database.0 file:hsqldb/casdb --dbname.0 xdb
5. Connect to the database (I use DbVisualizer) with the following settings:
````Driver (JDBC): HSQLDB server
Database Server: localhost
Database Port: 9001
Database: xdb
Database Userid: SA
Database Password: (blank)
````
6. Run the user creation commands.
