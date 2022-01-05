# Introduction 

This page contains details about DB2 monitoring tool, sample and an explanation

# Environments

## Env1 

| Property | Value |
| ----- | ----- |
| Hardware | Commodity notebook
| DB2 version | DB2 11.5.6
| CPU | 8 cores
| RAM | 32 GB
| Storage | SSD disk
| Workload | (homegrown DB2 XML performance tool, intensive JMeter workload updating XML column)

# DB2Mon

https://www.ibm.com/support/pages/performance-monitor-data-collection-and-reports-using-db2mon

Common concepts 
| Concept | Description | Link
| ---- | ---- | -----
| Activity | Every DML,DDL,CALL,LOAD. Only execution of the access plan | https://www.ibm.com/docs/en/db2/11.5?topic=identification-activities
| The package cache | An area of memory that DB2 uses to store access plans | https://datageek.blog/en/2016/09/20/db2-memory-area-in-depth-the-package-cache/
| "Compile" | Explicit compiles are compilations directly initiated by a user request such as a bind, rebind, prepare or execute immediate | https://www.ibm.com/docs/en/db2/9.7?topic=elements-total-compile-time-total-compile-time
| "Section" | A section is the DB2 UDB executable version of a SQL statement | https://www.progress.com/tutorials/odbc/db2-udb

## Find the database throughput section near the beginning to identify work done by the system

Throughput metrics at database level

| Metric | Meaning | Sample value | Env1 | Comment
| ----- | ------- | ---------- | ------ | -------
| TS_DELTA | db2mon time parameter | 35 | 121
| ACT_PER_S | Number of completed activities per second | 22629.7 | 641.7
| CMT_PER_S | Number of commits per second | 2361.1 | 641.4 | 
| RB_PER_S | Rollback per second | 0.0 | 0.0
| DDLCK_PER_S | Deadlock per second | 0.0 | 0.0
| SEL_P_S | Selects per second | 13089.6 | 0.0
| UID_P_S | Update/Insert/Delete statements per second | 641.6 | 641.6
| ROWS_INS_P_S | Rows inserted per second | 4364.0 | 6.6
| ROWS_UPD_P_S | Rows updated per second | |  641.4 
| ROWS_RET_P_S | Rows returned per second | | 0.0
| ROWS_MOD_P_S | Rows modified per second | | 648.0
| PKG_CACHE_INS_P_S | The total number of times that a requested section was not available for use and had to be loaded into the package cache / per second | | 0.2
| P_RD_PER_S | Number of physical reads from containers to buffer pools per second |  | 26.5

## Analysis of processing time for the database

Time breakdown at database level (wait + processing)

<br>
Most time is spent executing sections (PCT_SECTION includes processing and wait times for SQL), with a chunk that is also spent in commit processing – which is considered normal.<br>
<br>

PCT_COMPILE: Spotting high compile times (over 15%) on a transactional system can be a sign of an application that is not following the best practice of using parameter markers and is instead using literals.<br>

| Metric | Meaning | Sample value | Env1 | Comment
| ----- | ------- | ---------- | ------ | -------
| TOTAL_RQST_TM | The total amount of time spent working on requests. | 1035374 | 2209856
| PCT_COMPILE | Percentage of request time spent on explicit compile | 0.04 | 0.05 | 
| PCT_SECTION | Percentage of request time spent on executing section | 78.59 | 2.21 
| PCT_SORT | Percentage of request time spent on executing sorting inside section | 0.74 | 0.0
| PCT_COL | Percentage of request time spent on accessing column data in columnar tables | 0.0 | 0.0
| PCT_COL_SYNOP | Percentage of request time spent accessing column synopsis tables | 0.0 | 0.0
| PCT_COMMIT | Percentage of request time spent on commits | 9.38 | 91.59
| PCT_RBACK | Percentage of request time spent on rollbacks | 0.0 | 0.0
| PCT_CONN | Percentage of request time spent on connects or reconnects | 0.0 | 0.0
| PCT_RTN_USR_CODE | Percentage of request time spent on total amount of time spent executing in routines outside DB2, usually user code routines | 0.0 | 0.0
| PCT_BACKUP | The percentage of request time spent on online backups | 0.0 | 0.0
| PCT_IDX_BLD | The percentage of request time spent on index creation or recreation | 0.0 | 0.0
| PCT_RUNSTATS | The percentage of request time spent on creating stat, running runstats | 0.0 | 0.0
| PCT_REORG | The percentage of request time spent on performing reorg | 0.0 | 0.0
| PCT_LOAD | The percentage of request time spent on loading | 0.0 | 0.0

## Analysis of time spent waiting by the database. This report is often the most important top-level information on performance health

Wait times at database level


| Metric | Meaning | Sample value | Env1 | Comment
| ----- | ------- | ---------- | ------ | -------
| TOTAL_RQST_TM | The total amount of time spent working on requests (The same as above) | 1035374 | 2209856
| TOTAL_WAIT_TM | The total amount of time spent on waiting | 732450 | 2176203
| PCT_RQST_WAIT | The percentage of total time spent on waiting | 70.74 | 98.47
| PCT_LOCK | The percentage of total time spent on waiting on locks | 1.31 | 0.00
| 