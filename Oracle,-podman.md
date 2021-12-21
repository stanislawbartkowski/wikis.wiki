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

# Create a container


