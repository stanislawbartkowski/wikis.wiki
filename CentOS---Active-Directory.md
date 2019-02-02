## Inspiration
CentOS - Active Directory integration is quite easy and straightforward although not everything is obvious from the beginning.<br>
A very good description can be found here https://www.rootusers.com/how-to-join-centos-linux-to-an-active-directory-domain/. During my test, I was using CentOS 7.6 host and Windows 2016 Active Directory Domain Controller.<br>
The purpose is to have Linux users and groups managed by Active Directory. The user can be created, authenticated and assigned to the group through Active Directory Domain.
## Prerequisites
CentOS hosts and Windows Active Directory is up and running.<br>
Very important thing: Active Directory Domain name should match Windows 2016 host name. In my test environment Active Directory Domain name is *verse1.fyre.net* but Windows 2016 host name is different. So I added *verse1.fyre.net* entry to /etc/hosts file to map *verse1.fyre.net* to a proper IP address.
## Install client software
* yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python -y
## Check that AD Domain is visible
* realm discover verse1.fyre.net
```
fyre.net
  type: kerberos
  realm-name: FYRE.NET
  domain-name: fyre.net
  configured: no
  server-software: active-directory
  client-software: sssd
  required-package: oddjob
  required-package: oddjob-mkhomedir
  required-package: sssd
  required-package: adcli
  required-package: samba-common-tools
```
## Join AD Domain
It is the only moment when AD Administrator credentials are necessary.
* realm join verse1.fyre.net 
(Administrator password should be at hand)
This command should configure /etc/krb5.conf and /etc/sssd/sssd.conf. Also proper entry in AD Directory container should be created.
* realm list
```
fyre.net
  type: kerberos
  realm-name: FYRE.NET
  domain-name: fyre.net
  configured: kerberos-member
  server-software: active-directory
  client-software: sssd
  required-package: oddjob
  required-package: oddjob-mkhomedir
  required-package: sssd
  required-package: adcli
  required-package: samba-common-tools
  login-formats: %U@fyre.net
  login-policy: allow-realm-logins
```

![alt text](https://github.com/stanislawbartkowski/wikis/blob/master/Zrzut%20ekranu%20z%202019-02-02%2023-34-37.png)

