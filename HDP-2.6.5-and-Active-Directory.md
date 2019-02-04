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
Firstly test that non-secure connection is working. Run the command:
> ldapsearch -b "cn=hadoop,dc=fyre,dc=net"   -W  -D hadoopadmin@FYRE.NET  -H ldap://verse1/fyre.net<br>

The next step is to enable secure connection. Obtain Active Directory Domain certificate authority (CA).
Windows:<br>
Certificate Authority -> (domain) -> Properties -> General -> View Certificates -> Details -> Copy to file -> Base-4 encoded X.509






