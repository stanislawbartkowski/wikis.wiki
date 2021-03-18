# Remove the welcome page from httpd

https://www.thegeekdiary.com/how-to-disable-the-default-apache-welcome-page-in-centos-rhel-7/

> cd /etc/httpd/conf.d<br>
> mv welcome.conf welcome.conf.arch<br>
> systemctl restart httpd

# PostgreSQL, create role and database
> CREATE ROLE \<user\> LOGIN PASSWORD '\<password\>';<br>
> CREATE DATABASE \<database\> OWNER \<user\> ENCODING 'UTF8';

# Set locale regardless of ssh client locale

> vi /etc/profile<br>
```
export LANG=en_US.UTF-8
export LANGUAGE=en_US.UTF-8
export LC_COLLATE=C
export LC_CTYPE=en_US.UTF-8
```
# PostgreSQL-13
https://computingforgeeks.com/how-to-install-postgresql-13-on-centos-7/<br>

> yum -y install https://download.postgresql.org/pub/repos/yum/reporpms/EL-7-x86_64/pgdg-redhat-repo-latest.noarch.rpm<br>
> yum install postgresql13<br>

# PostgreSQL backup, restore
https://www.postgresql.org/docs/12/backup-dump.html#BACKUP-DUMP-RESTORE

> pg_dump -h broth1 -U \<user\> \<dbname\>   \> dump.backup<br>
> psql --set ON_ERROR_STOP=on \<dbname\> < dump.backup

# Ports

* netstat -tulpn (listening ports)
* netstat -anp
* ss -tunlp4
* nc -zv db2a3 50000

# PostgreSQL ERROR: no more connections allowed

> SELECT name, current_setting(name)  FROM pg_settings  WHERE name = 'max_connections';<br>

> select pg_terminate_backend(pid)  from pg_stat_activity where state = 'idle'  and query_start < current_timestamp - interval '5 minutes';<br>
# OpenShift, a project is "terminating" but still alive

In this example, the project "rook-ceph" got zombie status.<br>

Go to Project->rook-ceph->Yaml<br>
Go to "Message" section at the end and there is a reason for slowly dying, the project cannot dissapear because of dependencies.<br>
```
    message: >-
        Some content in the namespace has finalizers remaining:
        cephblockpool.ceph.rook.io in 1 resource instances,
        cephfilesystem.ceph.rook.io in 1 resource instances
```
Next step is to find the dependent objects, they are not listed in the *rook-ceph* project scope.<br>
Goto Explore->Find->*Ceph* (partial name) -> a number of resources are reported.<br>
CephBlockPool -> Instances -> *replicapool* -> YAML<br>
```
  namespace: rook-ceph
  finalizers:
    - cephblockpool.ceph.rook.io
spec:
```
It looks, that *replicapool* cannot be terminated because *finalizer* hook is blocked for some unspecified reason. So the only solution is simply to remove *cephblockpool.ceph.rook.io* and release *replicapool* off the hook.
```
namespace: rook-ceph
  finalizers: []
spec:
```
The same rescue mission for *CephFilesystem*.
# GitHub Maven
https://docs.github.com/en/packages/guides/configuring-apache-maven-for-use-with-github-packages<br>

Important: user lower case in artifact name <br>

> vi ~/.m2/settings.xml<br>

```XML
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                      http://maven.apache.org/xsd/settings-1.0.0.xsd">

  <activeProfiles>
    <activeProfile>github</activeProfile>
  </activeProfiles>

  <profiles>
    <profile>
      <id>github</id>
      <repositories>
         <repository>
          <id>central</id>
          <url>https://repo1.maven.org/maven2</url>
          <releases><enabled>true</enabled></releases>
          <snapshots><enabled>true</enabled></snapshots>
        </repository>
        <repository>
          <id>github</id>
          <name>GitHub stanislawnartkowski Apache Maven Packages</name>
          <url>https://maven.pkg.github.com/stanislawbartkowski/RestService/</url>
                <releases><enabled>true</enabled></releases>
          <snapshots><enabled>true</enabled></snapshots>
        </repository>
      </repositories>
    </profile>
  </profiles>

  <servers>
    <server>
      <id>github</id>
      <username>stanislawbartkowski</username>
      <password>token</password>
    </server>
  </servers>
</settings>
```
pom.xml<br>
```XML 
   <distributionManagement>
        <repository>
            <id>github</id>
            <name>GitHub stanislawnartkowski Apache Maven Packages</name>
            <url>https://maven.pkg.github.com/stanislawbartkowski/RestService</url>
        </repository>
    </distributionManagement>
```

> mvn deploy<br>
# firewall 
## NFS
> firewall-cmd --permanent --add-service=nfs<br>
> firewall-cmd --permanent --add-service=rpc-bind<br>
> firewall-cmd --permanent --add-service=mountd<br>
## DB2
> firewall-cmd --permanent --add-port 50000/tcp<br>
# OpenSSL
| Command | Description |
| ---- | --- |
|openssl s_client -connect hdm2.sb.com:9091 | Secure connection, check certificate
|keytool -printcert -v -file DigiCertGlobalRootCA.crt | Display details about certificate

# S3
https://sysadminxpert.com/how-to-mount-s3-bucket-on-linux-instance/

> yum install automake fuse fuse-devel gcc-c++ git libcurl-devel libxml2-devel make openssl-devel<br>

> cd /usr/src<br>
> git clone https://github.com/s3fs-fuse/s3fs-fuse.git<br>
> cd s3fs-fuse<br>
> ./autogen.sh<br>
> ./configure<br>
> make<br>
> make install<br>
<br>
File with secrets.
<br>

> vi /etc/passwd-s3fs<br>
> chmod 600 /etc/passwd-s3fs<br>

Mount point.<br>

> vi /etc/fstab
```
s3fs#(bucket name)  /mnt/s3 fuse _netdev,rw,nosuid,nodev,allow_other,nonempty,noauto  0 0
```
# DB2 Warehouse on podman
## Installation
Obtain API key:<br>

https://www.ibm.com/support/knowledgecenter/SSCJDQ/com.ibm.swg.im.dashdb.doc/admin/get_image.html


Log on using the key.<br>
> sudo echo \<apikey\> | docker login -u iamapikey --password-stdin icr.io<br>

Pull the image as superuser.<br>
> sudo podman pull icr.io/obs/hdm/db2wh_ee:v11.5.5.0-db2wh-linux<br>

Start the container as a superuser.<br>

> sudo mkdir /var/db2warehouse<br>

> sudo podman run -d -it --privileged=true  --name=db2wh -v /var/db2warehouse:/mnt/bludata0 -v /var/db2warehouse:/mnt/blumeta0  -p 50000:50000 -p 50001:50001 -p 8443:8443 icr.io/obs/hdm/db2wh_ee:v11.5.5.0-db2wh-linux

It takes up to 15 minutes to get the container ready.
> sudo podman logs db2wh<br>

```
[102216.065789] start_dashDB_local.sh[61]: * Next steps:
[102216.067797] start_dashDB_local.sh[61]: *
[102216.069801] start_dashDB_local.sh[61]: * 1. If you were monitoring the container startup progress using docker logs
[102216.071772] start_dashDB_local.sh[61]: command, use Ctrl+c key-sequence to detach from the Docker logs console.
[102216.073794] start_dashDB_local.sh[61]: * 3. Log in to the web console using the following information:
[102216.075790] start_dashDB_local.sh[61]: *        URL: https://10.88.0.3:8443
[102216.077796] start_dashDB_local.sh[61]: *        Default user ID    : bluadmin
*        Default password   : eZ@U7kMys91jPxdGEQ2DeMXxEv_m3
[102217.052765] start_dashDB_local.sh[61]: * 4. For improved security, change the default bluadmin password
[102217.054850] start_dashDB_local.sh[61]: *        by running "docker exec -it Db2wh setpass <new password>".
[102217.056880] start_dashDB_local.sh[61]: *        For other user management, use the web console.
[102217.120904] start_dashDB_local.sh[61]: * Note: Db2wh is an example of a container name. Use the container name
[102217.121232] start_dashDB_local.sh[61]: that you specified for the docker run command.
[102217.123018] start_dashDB_local.sh[61]: *

```
Logon to the console using credentials provided, bluadmin/\<password\> <br>
## CLPPlus

> podman exec -it db2wh clpplus bluadmin/bluadmin@localhost:50000/BLUDB<br>
