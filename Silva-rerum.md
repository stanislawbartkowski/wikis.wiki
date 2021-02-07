# Remove the welcome page from httpd

https://www.thegeekdiary.com/how-to-disable-the-default-apache-welcome-page-in-centos-rhel-7/

> cd /etc/httpd/conf.d<br>
> mv welcome.conf welcome.conf.arch<br>
> systemctl restart httpd