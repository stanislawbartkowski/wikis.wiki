https://www.ibm.com/support/producthub/db2/docs/content/SSEPGG_11.5.0/com.ibm.db2.luw.db2u_openshift.doc/doc/t_install_db2CE_linux_img.html

Run as root.<br>
> podman pull ibmcom/db2<br>

Prepare configuration file. Modify values if needed.<br>
> vi .env_list<br>
```
LICENSE=accept
DB2INSTANCE=db2inst1
DB2INST1_PASSWORD=password
DBNAME=testdb
BLU=false
ENABLE_ORACLE_COMPATIBILITY=false
UPDATEAVAIL=NO
TO_CREATE_SAMPLEDB=false
REPODB=false
IS_OSXFS=false
PERSISTENT_HOME=true
HADR_ENABLED=false
ETCD_ENDPOINT=
ETCD_USERNAME=
ETCD_PASSWORD=
```

Prepare database storage.<br>

> mkdir /var/db2ce<br>
> podman  run  --name db2server --restart=always --detach --privileged=true -p 50000:50000 --env-file .env_list -v /var/db2ce:/database:Z ibmcom/db2<br>

Wait until *testdb* is created.<br>

> podman logs db2server<br>

Verify.<br>

> podman exec -it -u db2inst1  db2server bash<br>
> db2 list db directory<br>
```
 System Database Directory

 Number of entries in the directory = 1

Database 1 entry:

 Database alias                       = TESTDB
 Database name                        = TESTDB
 Local database directory             = /database/data
 Database release level               = 15.00
 Comment                              =
 Directory entry type                 = Indirect
 Catalog database partition number    = 0
 Alternate server hostname            =
 Alternate server port number         =

```

If there is a problem with the connection on port 50000, verify the port DB2 is listening to. <br>

> podman exec -it -u db2inst1  db2server bash<br>
> cat /etc/services
```
......
db2c_db2inst1      50000/tcp
db2c_db2inst1_ssl  50001/tcp
db2j_db2inst1      55000/tcp
DB2_db2inst1       60000/tcp
DB2_db2inst1_1     60001/tcp
DB2_db2inst1_2     60002/tcp
DB2_db2inst1_3     60003/tcp
DB2_db2inst1_4     60004/tcp
DB2_db2inst1_END   60005/tcp

```
Here the DB2 non-secure port is 50000.