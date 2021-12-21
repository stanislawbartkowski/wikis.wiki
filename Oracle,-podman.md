# Introduction

Several simple steps to start Oracle on podman/docker

# Oracle account

https://profile.oracle.com/myprofile/account/create-account.jspx

Download Oracle image

> podman login container-registry.oracle.com<br>

> podman pull container-registry.oracle.com/database/enterprise:latest<br>

> podman images<br>
```
REPOSITORY                                         TAG         IMAGE ID      CREATED       SIZE
container-registry.oracle.com/database/enterprise  latest      7ac2cb474399  2 months ago  8.19 GB
```

# External volume

> mkdir /var/oracle

> chmod 777 /var/oracle

# Firewall

Open a port if necessary

> firewall-cmd --permanent --add-port 1521/tcp<br>

> systemctl reload firewalld<br>

# Create a container

> podman run --name oracle -p 1521:1521 -d -e ORACLE_PWD=secret -v  /var/oracle:/opt/oracle/oradata:Z  container-registry.oracle.com/database/enterprise:latest

It takes up to 10 minutes to create a container and database.

Follow the progress:<br>

> podman logs oracle<br>
```
```
