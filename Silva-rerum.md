# Remove the welcome page from httpd

https://www.thegeekdiary.com/how-to-disable-the-default-apache-welcome-page-in-centos-rhel-7/

> cd /etc/httpd/conf.d<br>
> mv welcome.conf welcome.conf.arch<br>
> systemctl restart httpd

# PostgreSQL, create role and database
> CREATE ROLE \<user\> LOGIN PASSWORD '\<password\>';<br>
> CREATE DATABASE \<database\> OWNER \<user\> ENCODING 'UTF8';

# Set locale regardless of ssh client locale

> vi /etc/profile<br>
```
export LANG=en_US.UTF-8
export LANGUAGE=en_US.UTF-8
export LC_COLLATE=C
export LC_CTYPE=en_US.UTF-8
```