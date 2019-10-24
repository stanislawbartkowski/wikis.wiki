## Introduction
RCAC (row and column access control) is very nice DB2 feature inherited by BigSQL. In BigSQL, it can also be applied for Hadoop tables. It is explained in the following Knowledge Center articles. 
https://www.ibm.com/support/knowledgecenter/en/SSEPGG_11.5.0/com.ibm.db2.luw.admin.sec.doc/doc/c0057423.html

https://www.ibm.com/support/knowledgecenter/en/SSCRJT_6.0.0/com.ibm.swg.im.bigsql.doc/doc/admin_rcac_overview.html
Examples provided there are long and complicated, I will try to make it clear using simpler scenarios.<br>
The RCAC comes together with general SQL privileges. But SQL privileges are applied to the whole SQL object. For instance, the user can scan all table or is denied access at all. The RCAC is more granular, the user is allowed to scan only the subset of the table rows making the rest of the table invisible. The SQL privileges take precedence over RCAC, firstly the user should be granted access to the table and secondly the appropriate RCAC policy is resolved.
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
