1. Download and extract HSQL
2. Go to HSQL_HOME/data and create the file server.properties with the  following contents:
````
server.database.0=file:hsqldb/casdb
server.dbname.0=xdb
````
3. Still inside the data directory, run the following command in Terminal:

`java -classpath ../lib/hsqldb.jar org.hsqldb.server.Server`

4. After it generates the database, run it again with more parameters:

`java -classpath ../lib/hsqldb.jar org.hsqldb.server.Server --database.0 file:hsqldb/casdb --dbname.0 xdb`

5. Connect to the database (I use DbVisualizer) with the following settings:
````Driver (JDBC): HSQLDB server
Database Server: localhost
Database Port: 9001
Database: xdb
Database Userid: SA
Database Password: (blank)
````
6. Run the user creation commands:
```sql
DROP TABLE IF EXISTS USERS;
DROP TABLE IF EXISTS USERATTRS;

CREATE TABLE USERATTRS (
  id INT NOT NULL IDENTITY ,
  uid VARCHAR(50) NOT NULL,
  attrname VARCHAR(50) NOT NULL,
  attrvalue VARCHAR(50) NOT NULL
);


CREATE TABLE USERS (
  id INT NOT NULL IDENTITY ,
  uid VARCHAR(50) NOT NULL,
  psw VARCHAR(50) NOT NULL
);

INSERT INTO USERS (uid, psw)
VALUES ('mmoayyed', 'TheBestPasswordEver');

INSERT INTO USERATTRS (uid,  attrname, attrvalue)
VALUES ('mmoayyed', 'firstname', 'Misagh');

INSERT INTO USERATTRS (uid, attrname, attrvalue)
VALUES ('mmoayyed', 'lastname', 'Moayyed');

INSERT INTO USERATTRS (uid, attrname, attrvalue)
VALUES ('mmoayyed', 'phone', '+13476452319');
```
