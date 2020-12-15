# DB2 HADR

HADR, High Availability and Disaster Recovery is an outstanding feature of DB2. How it works is described below.

https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.admin.ha.doc/doc/c0011267.html

HADR is available in all genres of DB2 including free Community Edition.

https://www.ibm.com/cloud/blog/announcements/ibm-db2-developer-community-edition

Setting up and exploiting the full power of DB2 HADR can be scary and seems to be complex, there is even a free Redbook analyzing all aspects of DB2 High Availability across all platforms supported. http://www.redbooks.ibm.com/abstracts/sg247363.html

There is also good news, the basic configuration is easy and straightforward and can be completed in several clear steps.

https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.admin.ha.doc/doc/t0011725.html

Below I'm describing how to build a minimal but powerful HADR cluster starting from scratch. Having grasped the basics, it is pretty easy to jump into more complex customer use cases.

# Prerequsities

* DB2: DB 11.5 Community Edition<br>
* Two Linux hosts, free Centos 7/8 and VM machines.<br>
* Assume hostnames *db1.sb.com* and *db2.sb.com*<br>
* DB2 is installed on both hosts and *db2inst1* instance is created.<br>

Run *db2sampl* on *db1.sb.com* command to create *SAMPLE* database.

# Configure SAMPLE on *db1.sb.com* as a primary database

## Enable archive logging for SAMPLE







