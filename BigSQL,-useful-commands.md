## Links
BigSQL 5, knowledge centre https://www.ibm.com/support/knowledgecenter/en/SSCRJT_5.0.4/com.ibm.swg.im.bigsql.welcome.doc/doc/welcome.html<br>
DB2 11.1 https://www.ibm.com/support/knowledgecenter/en/SSEPGG_11.1.0/com.ibm.db2.luw.welcome.doc/doc/welcome.html<br>
DB2, catalog views https://www.ibm.com/support/knowledgecenter/en/SSEPGG_11.1.0/com.ibm.db2.luw.sql.ref.doc/doc/r0011297.html<br>
DB2, monitoring views
https://www.ibm.com/support/knowledgecenter/SSEPGG_11.1.0/com.ibm.db2.luw.sql.rtn.doc/doc/c0053963.html<br>
## DB2 privileges
> db2 "select * from syscat.dbauth"<br>
> db2 "select * from sysibmadm.privileges"<br>
> db2 "select * from sysibmadm.privileges where authidtype = 'G'"<br>
> db2 "select * from sysibmadm.privileges where authidtype = 'R'"<br>
> db2 "SELECT AUTHID, PRIVILEGE, OBJECTNAME, OBJECTSCHEMA, OBJECTTYPE FROM SYSIBMADM.PRIVILEGES"<br>
> db2 "select * from sysibmadm.privileges where objectname='<object name>'"<br>
> db2 "select * from syscat.tabauth where tabname='table name'"<br>
> db2 "selectarchar(grantor,20), varchar(tabschema,20), varchar(grantee,35), granteetype, controlauth, alterauth, deleteauth, insertauth, selectauth from syscat.tabauth where tabname = 'table name'" <br>
## All privileges
> db2look -d bigsql -xd
## Group membership, how BigSQL resolves it
> SELECT * FROM TABLE (SYSPROC.AUTH_LIST_GROUPS_FOR_AUTHID('user name'))
## Roles
> db2 "select * from syscat.roles"<br>
> db2 "select * from SYSCAT.ROLEAUTH"
## Dependency
> db2 "select dtype, varchar(owner,20), btype, varchar(bschema,20), varchar(bname,35) from syscat.tabdep where tabname='table name'"<br>
## Invalid objects
> db2 "SELECT * FROM SYSCAT.INVALIDOBJECTS"<br>

Output a list of invalid views<br>
>db2 "SELECT 'DROP VIEW', TRIM(OBJECTSCHEMA) || '.' || TRIM(OBJECTNAME) || ';'  FROM SYSCAT.INVALIDOBJECTS WHERE  objecttype = 'V'"
## Revalidate objects
> db2 "CALL SYSPROC.ADMIN_REVALIDATE_DB_OBJECTS(NULL, 'SYSIBMADM', NULL)" 
## Extract BigSQL detailed error message
> db2 "SELECT * FROM table(SYSHADOOP.LOG_ENTRY('BSL-4-3affb758a', 30, 30))"
## Query to discover tables managed by DB2, not Hive/HBase tables
> select rtrim(tabschema) || '.' || tabname, tbspace from syscat.tables where tbspaceid > 1 and tbspace <> 'SYSTOOLSPACE'
## List of database schemas
>  db2 "select * from syscat.schemata"
## Body of the view
> db2 "SELECT TEXT FROM SYSCAT.VIEWS WHERE VIEWNAME = 'view name' and viewschema = 'view schema'"
## Discover the owner of the table
> db2 "SELECT VARCHAR(TABSCHEMA,20),VARCHAR(OWNER,20) FROM SYSCAT.TABLES WHERE TABNAME = 'table name'"
