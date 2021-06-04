# Steps to install CPD 3.1.5

# Prerequisities

CPD repositories are protected. Before starting the installation, prepare you authorized credentials: user/password

https://docs.cloudera.com/cdp-private-cloud-base/7.1.5/installation/topics/cdpdc-before-you-install.html

* Passwordless connection between Cloudera Manager host and other hosts
* Disable firewall
* Disable SELinux
* NTP service running

# Yum repository for Cloudera Manager

> https://[username]:[password]@archive.cloudera.com/p/cm7/7.3.1/redhat7/yum/cloudera-manager.repo

Add credentials to downloaded *cloudera-manager.repo*

```
[cloudera-manager]
name=Cloudera Manager 7.3.1
baseurl=https://archive.cloudera.com/p/cm7/7.3.1/redhat7/yum/
gpgkey=https://archive.cloudera.com/p/cm7/7.3.1/redhat7/yum/RPM-GPG-KEY-cloudera
username=[username]
password=[password]
gpgcheck=1
enabled=1
autorefresh=0
type=rpm-md
```

> yum repolist<br>
```
cloudera-manager Cloudera Manager 7.3.1   6
```

# Install Cloudera Manager 

https://docs.cloudera.com/cdp-private-cloud-base/7.1.5/installation/topics/cdpdc-install-cm-packages2.html

>  yum install cloudera-manager-daemons cloudera-manager-agent cloudera-manager-server<br>
