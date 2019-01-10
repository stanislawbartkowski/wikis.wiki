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
> yum install mlocate telnet
