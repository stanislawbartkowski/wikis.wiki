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
