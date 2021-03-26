https://www.ibm.com/support/producthub/db2/docs/content/SSEPGG_11.5.0/com.ibm.db2.luw.db2u_openshift.doc/doc/t_install_db2CE_linux_img.html

Run as root.<br>
> podman pull ibmcom/db2<br>

Prepare configuration file.<br>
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
> podman  run  --name db2server --restart=always --detach --privileged=true -p 50000:50000 --env-file .env_list -v /var/db2ce:/database ibmcom/db2<br>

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