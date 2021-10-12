# List of containers in Storage Groups

> SELECT VARCHAR(STORAGE_GROUP_NAME, 30) AS STOGROUP, VARCHAR(DB_STORAGE_PATH, 40)   AS STORAGE_PATH FROM TABLE(ADMIN_GET_STORAGE_PATHS('',-1)) AS T

# Change transaction log size

> db2 update db cfg for <database> using logsecond 124<br>
> db2 update db cfg for <database> using logprimary 125<br>

# Stop DB2 forcing off

> db2stop force<br>

# Workload Management

> SELECT * FROM SYSCAT.SERVICECLASSES<br>
> SELECT * FROM SYSCAT.THRESHOLDS<br>
> SELECT * FROM  SYSCAT.WORKLOADS<br>
>SELECT * FROM TABLE(MON_GET_QUEUE_STATS('','','',-1))<br>