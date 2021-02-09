# DB2 server 

How to enable SSL for DB2 server: https://github.com/stanislawbartkowski/wikis/wiki/DB2-HADR#db2-on-tls

# DB2 command-line client

https://github.com/stanislawbartkowski/wikis/wiki/DB2-HADR#db2-client-on-ssl

# Java client

## DB2 server

Find the location of certificate keystore and the certificate label.<br>

> db2 get dbm cfg | grep -i SSL_SVR_KEYDB

```
SSL server keydb file                   (SSL_SVR_KEYDB) = /home/db2inst1/security/db2.kdb
```
> db2 get dbm cfg | grep -i SSL_SVR_LABEL<br>
```
 SSL server certificate label            (SSL_SVR_LABEL) = db2
```
Export server certificate.<br>
