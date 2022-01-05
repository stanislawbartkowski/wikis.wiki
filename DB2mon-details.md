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

## Find the database throughput section near the beginning to identify work done by the system

Throughput metrics at database level

| Metric | Meaning | Sample value | Env1 | Comment
| ----- | ------- | ---------- | ------ | -------
| TS_DELTA | db2mon time parameter | 35 | 121