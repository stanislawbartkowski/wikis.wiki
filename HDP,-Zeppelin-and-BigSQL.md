# Introduction
This article describes how to connect Zeppelin Spark2/Scala notebook with IBM BigSQL
# Configure Interpreter
Spark2 Interpreter should be configured to include DB2 JDBC driver.<br>
Localize db2jcc4.jar file.<br>
> locate db2jcc4.jar<br>

If the driver does not exist on the Zeppelin node, copy the file from BigSQL Head or Worker node and put in /usr/share/java directory
```bash
ls /usr/share/java/db2jcc4.jar 
/usr/share/java/db2jcc4.jar
```
Then configure the Intepreter. In Zeppelin -> Interpreter -> *spark2*, add *spark.jars* property pointing to the driver jar file.
![](https://github.com/stanislawbartkowski/wikis/blob/master/img/Zrzut%20ekranu%20z%202019-07-04%2016-12-08.png)
# Load BigSQL table as DF 
Collect data to prepare DB2 JDBC URL

| Property | Description | Example |
|:---|:---|:--|
| Host | BigSQL Head hostname | aa1.fyre.ibm.com
| Port | BigSQL port | 32051
| User | BigSQL user | bigsql
| Password | BigSQL user password | ****
| Database | BigSQL database to connect to | BIGSQL

Verify that DB2 JDBC driver jar is properly located
> Class.forName("com.ibm.db2.jcc.DB2Driver")<br>
Prepare URL<br>
> val jdbcUsername = "bigsql"<br>
> val jdbcPassword = *****<br>
>val jdbcHostname = "aa1.fyre.ibm.com"<br>
> val jdbcPort = 32051<br>
> val jdbcDatabase ="bigsql"<br>
> val jdbcUrl = s"jdbc:db2://${jdbcHostname}:${jdbcPort}/${jdbcDatabase}:user=${jdbcUsername};password=${jdbcPassword};"<br>
> val connProp = new java.util.Properties()<br>
> connProp.setProperty("driver", "com.ibm.db2.jcc.DB2Driver") <br>

Load table, here PERFDB.CUSTOMER<br>
> val customerDF = spark.read.jdbc(jdbcUrl, "PERFDB.CUSTOMER", connProp).cache<br>

Run several commands to make sure that the table is loaded
> customerDF.show<br>
> customerDF.createOrReplaceTempView("CUSTOMER")<br>
> %sql SELECT COUNT(*) FROM CUSTOMER<br>

## Enjoy the combined power of IBM BigSQL and Spark
