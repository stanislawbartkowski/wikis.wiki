# Cloudera on Active Directory

https://docs.cloudera.com/cdp-private-cloud-base/7.1.3/security-kerberos-authentication/topics/cm-security-kerberos-enabling-step4-kerberos-wizard.html

# Prerequisities

Make necessary changes in Active Directory. More information: https://github.com/stanislawbartkowski/wikis/wiki/HDP-2.6.5-3.1-and-Active-Directory<br>

* Create AD container for Cloudera service accounts
* Create Active Directory user authorized to manage the container.
https://github.com/stanislawbartkowski/wikis/wiki/HDP-2.6.5-3.1-and-Active-Directory#create-container-and-administrator-account-in-active-directory

# HDFS superuser

https://docs.cloudera.com/cdp-private-cloud-base/7.1.3/security-kerberos-authentication/topics/cm-security-kerberos-enabling-step5-create-hdfs-superuser.html

After Kerberization, it is not possible to run privileged HDFS commands: *sudo -u hdfs  ...*. The solution is to define alternative HDFS superuser group and create equivalent Kerberos account. 

# /etc/krb5.conf

If *krb5.conf* is not managed by Cloudera, make sure that */etc/krb5.conf* are properly configured.

Realm section contains hostnames or IP addresses for KDC and ADMIN servers. <br>

```
FYRE.NET = {

        kdc = verse1.fyre.ibm.com
        admin_server = verse1.fyre.ibm.com

 }

```

Keyring credentials cache is disabled.<br>
```
# default_ccache_name = KEYRING:persistent:%{uid}

```