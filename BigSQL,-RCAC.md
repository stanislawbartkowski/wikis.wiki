## Introduction
RCAC (row and column access control) is very nice DB2 feature inherited by BigSQL. In BigSQL, it can also be applied for Hadoop tables. It is explained in the following Knowledge Center articles. 
https://www.ibm.com/support/knowledgecenter/en/SSEPGG_11.5.0/com.ibm.db2.luw.admin.sec.doc/doc/c0057423.html

https://www.ibm.com/support/knowledgecenter/en/SSCRJT_6.0.0/com.ibm.swg.im.bigsql.doc/doc/admin_rcac_overview.html
Examples provided there are long and complicated, I will try to make it clear using simpler scenarios.<br>
The RCAC complements general SQL privileges. SQL privileges are applied to the whole SQL object. For instance, the user can scan all table or is denied access at all. The RCAC is more granular, the user is allowed to scan only the subset of the table rows making the rest of the table invisible. The SQL privileges take precedence over RCAC, firstly the user should be granted access to the table and secondly the appropriate RCAC policy is resolved.
## Very simple example
Let's create a simple DB2 table.
```SQL
db2 "create schema testdb"
db2 "create hadoop table testdb.testra (x int, name varchar(100))"
db2 "insert into testdb.testra values(1,'name1'),(2,'name2'),(3,'name3')"
```
Assume four DB2 users.

| User | Rows visible
|--|--|
| user1 | Rows X=1
| user2 | Rows X=2
| user3 | All rows
| user4 | No rows

Create RCAC policy 
```SQL
db2 "CREATE OR REPLACE PERMISSION testdb_rows ON testdb.testra as T for rows where (TRIM(SESSION_USER) = 'USER1' AND T.X = 1) OR (TRIM(SESSION_USER) = 'USER2' AND T.X = 2)   OR TRIM(SESSION_USER) = 'USER3' ENFORCED FOR ALL ACCESS enable"
```
Enable table for RCAC
```SQL
db2 "ALTER TABLE testdb.testra  ACTIVATE ROW ACCESS CONTROL"
```
That's all, now try to run SELECT command against the table after authenticating as appropriate user.
<br>
> db2 "select * from testdb.testra"

As user1
```
X           NAME                                                                                                
----------- ----------------------------------------------------------------------------------------------------
          1 name1                                                                                               

  1 record(s) selected.
```

As user2
```
X           NAME                                                                                                
----------- ----------------------------------------------------------------------------------------------------
          2 name2                                                                                               

  1 record(s) selected.

```

As user3
```
X           NAME                                                                                                
----------- ----------------------------------------------------------------------------------------------------
          1 name1                                                                                               
          2 name2                                                                                               
          3 name3                                                                                               

  3 record(s) selected.

```
As user4
```
X           NAME                                                                                                
----------- ----------------------------------------------------------------------------------------------------

  0 record(s) selected.

```


RCAC policy is also enforced for other DML commands, UPDATE, DELETE and INSERT. For instance, user1 is allowed only to touch or insert rows meeting the expression defined in CREATE PERMISSION command, here X=1, and rejected for other rows.

As user1<br>

>db2 "insert into testdb.testra values(1,'name11')"
```
DB20000I  The SQL command completed successfully.
```

>db2 "insert into testdb.testra values(2,'name22')"
```
DB21034E  The command was processed as an SQL statement because it was not a 
valid Command Line Processor command.  During SQL processing it returned:
SQL20471N  The INSERT or UPDATE statement failed because a resulting row did 
not satisfy row permissions.  SQLSTATE=22542
```
### More complicated example