# Introduction

https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.admin.sec.doc/doc/c0005483.html

Also useful: https://www.ibm.com/support/producthub/db2w/docs/content/SSCJDQ/com.ibm.swg.im.dashdb.security.doc/doc/audit_policy_guidelines.html
<br>
Auditing is a way to monitor and control how database users or services are accessing database object. Auditing is frequently used by the database administrators or auditors for security reasons, to detect and prevent access to sensitive data and discover any suspicious or not expected behaviour.
<br>
DB2 provides a very powerful facility to monitor all aspects of a database or instance activity.

# DB2 auditing 

Two kinds of auditing are available: instance level and database level. Instance level audit monitors activities outside databases like creating and dropping databases, databases level audit keeps control over activities related to database objects like tables, views or triggers.<br>
<br>
Auditing is not activated by default. Instance level audit is controlled by *db2audit* tool, a database-level audit is controlled by *AUDIT* SQL command.<br>
<br>
Auditing can be general, all activities are collected, or more granular, an only certain type of events are under control. 


