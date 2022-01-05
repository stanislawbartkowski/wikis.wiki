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