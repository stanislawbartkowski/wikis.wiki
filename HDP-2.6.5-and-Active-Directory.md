## Inspiration
Enabling HDP for Kerberos/Active Directory is an easy and straightforward task but can be a nightmare for the first time. One can spend a lot of time trying to guess what to do next or when problems come up. Below I will describe step by step how to secure HDP cluster by Active Directory.
## Prerequisites
The procedure is described here: https://docs.hortonworks.com/HDPDocuments/HDP2/HDP-2.6.5/bk_security/content/_kerberos_overview.html<br>
Test environment:<br>
* Windows 2016 and Active Directory (hostname: verse1.fyre.net, domain name: FYRE.NET)
* CentOS 7.6 cluster, already controlled by Active Directory (https://github.com/stanislawbartkowski/wikis/wiki/CentOS---Active-Directory)
* HDP 2.6.5 installed
## Create container and administrator account in Active Directory
To avoid mixing Hadoop principals with regular Windows users, it is a good practice to create a separate container in Active Directory tree and a specialize admin account to manage the container. The admin account should have delegated control of "Create, delete, and manage user accounts" in the container. The admin account is necessary only during enabling Kerberos and any time a new HDP service is added or deleted. If HDP layout is stable, the account can be disabled to avoid any security risk. <br>
![alt](https://github.com/stanislawbartkowski/wikis/blob/master/img/Zrzut%20ekranu%20z%202019-02-04%2015-20-03.png)
In the example above:
* Container CN : CN=hadoop,DC=fyre,DC=net
* Admin account : CN=hadoopadmin,CN=hadoop,DC=fyre,DC=net
* Admin Kerberos principal: hadoopadmin@FYRE.NET
# Configure secure LDAP connection between Ambari server and Active Directory
## Test non-secure connection
Firstly test that non-secure connection is working. Run the command:
> ldapsearch -b "cn=hadoop,dc=fyre,dc=net"   -W  -D hadoopadmin@FYRE.NET  -H ldap://verse1/fyre.net<br>
## Get AD certificate
Check that AD is responding on a secure port.
> openssl s_client -connect verse1.fyre.net:636<br>

Obtain Active Directory Domain certificate authority (CA).
Windows:<br>
Certificate Authority -> (domain) -> Properties -> General -> View Certificates -> Details -> Copy to file -> Base-4 encoded X.509
![alt](https://github.com/stanislawbartkowski/wikis/blob/master/img/Zrzut%20ekranu%20z%202019-02-04%2016-16-06.png)
The certificate is a text file and can be safely copied and pasted.
```
-----BEGIN CERTIFICATE-----
MIIF0zCCBLugAwIBAgITSAAAAAS50zoLbfaRKwAAAAAABDANBwwwkdleoe12l2l3
.............
1qaw23w044kfkBh/XIac6H4qHuYmH9cHX3wl3IVpUx8R/Mharls0SRMpvG2hk8x0
/pseem9sgQ==
-----END CERTIFICATE-----
```
## Configure CentOS secure LDAP
Copy Active Directory CA to /etc/openldap/ad.cert (can be any other location)
> vi /etc/openldap/ad.cert
(copy and paste)
Modify /etc/openldap/ldap.conf file
> vi /etc/openldap/ldap.conf
```
...
#TLS_CACERTDIR  /etc/openldap/certs
TLS_CACERT /etc/openldap/ad1.cert
...
```
Run ldapsearch again using secure connection (the only difference with non-secure is **ldaps**)
> ldapsearch -b "cn=hadoop,dc=fyre,dc=net"   -W  -D hadoopadmin@FYRE.NET  -H ldaps://verse1.fyre.net<br>

The command should yield the same result as non-secure
## LDAPS troubleshooting
If the non-secure connection is working and secure is failing then the problem is related to invalid certificate.
Run *ldapsearch* again with debug option and try to figure out the reason.
> ldapsearch -b "cn=hadoop,dc=fyre,dc=net"   -W  -D hadoopadmin@FYRE.NET  -H ldaps://verse1.fyre.net -d 1<br>