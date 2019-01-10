# Introduction<br>
How to Kerberize the CentOS/RedHat host and enable for LDAP/LDAPS authorization? It is described in many places but the information is dispersed. So I decided to prepare and bring a simple set of steps to achieve the goal, from scratch. The result is obvious and straightforward.
* Define the users and the group membership in LDAP.
* Enable for LDAPS (secure LDAP)
* Authenticate in Kerberos.
# Test environment<br>
The target host is KVM machine and two docker containers: Kerberos and LDAP. The docker containers can be installed on the KVM host or on the separate host.
# Prepare CentOS KVM machine.
http://isoredirect.centos.org/centos/6/isos/x86_64/<br>
Download the minimal installation of CentOS 7 system. Assume that the hostname of the machine is centos7/centos7.sb.com
Immediately upgrade and install several useful tools.
> yum update<br>
> yum install mlocate telnet ntp<br>

Kerberos tickets are time-limited, so proper timing is essential.

>systemctl enable ntpd<br>
>systemctl start ntpd<br>
> ntpstat
```
synchronised to NTP server (91.233.70.230) at stratum 2 
   time correct to within 198 ms
   polling server every 64 s
```
# Install MIT Kerberos
There are several options available: reuse existing Kerberos, install Kerberos on the same or separate host or use Kerberos as Docker container. During my test, I was using the Docker-Kerberos version: https://github.com/stanislawbartkowski/docker-kerberos. Follow the instruction provided.
Create the container, the realm name is CENTOS.COM.REALM. Assume that Kerberos hostname is kerberos.sb.com.
> docker run -d --name kerberos -p 749:749 -p 88:88 -e REALM=CENTOS.COM.REALM ubuntu-kerberos
# Install and configure Kerberos client 
Install Kerberos client software on CentOS machine

