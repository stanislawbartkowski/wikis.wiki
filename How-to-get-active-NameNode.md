## Problem
If HA (high availability) is enabled, one NameNode is active and the second is passive. But which one? While dealing with WebHDFS, the request should be sent to the active NameNode, otherwise, the request will be rejected. Sounds strange, but it looks that there is not Ambari REST API answering the question.

## Knox Gateway
The obvious solution is to use Knox GateWay. If properly configured, the gateway will direct the request to the currently active NameNode.<br>
https://docs.cloudera.com/HDPDocuments/HDP3/HDP-3.0.1/configuring-proxy-knox/content/setting_up_knox_services_for_ha.html

## Query JMX
https://docs.cloudera.com/HDPDocuments/HDP3/HDP-3.1.0/data-storage/content/using_jmx_for_accessing_hdfs_metrics.html<br>
The query to extract if NameNode is active or passive.The {hostname} should be the hostname of the node where NameNode, active or passive, is installed.<br>
> curl http://{hostname}:50070/jmx?qry=Hadoop:service=NameNode,name=NameNodeStatus
Example assuming that *hurds1.fyre.ibm.com* and *a1.fyre.ibm.com* nodes contain NameNodes.<br>
> curl http://hurds1.fyre.ibm.com:50070/jmx?qry=Hadoop:service=NameNode,name=NameNodeStatus
```
{
  "beans" : [ {
    "name" : "Hadoop:service=NameNode,name=NameNodeStatus",
    "modelerType" : "org.apache.hadoop.hdfs.server.namenode.NameNode",
    "NNRole" : "NameNode",
    "HostAndPort" : "hurds1.fyre.ibm.com:8020",
    "SecurityEnabled" : false,
    "LastHATransitionTime" : 0,
    "BytesWithFutureGenerationStamps" : 0,
    "SlowPeersReport" : null,
    "SlowDisksReport" : null,
    "State" : "standby"
  } ]
}
```
> curl http://a1.fyre.ibm.com:50070/jmx?qry=Hadoop:service=NameNode,name=NameNodeStatus
```
{
  "beans" : [ {
    "name" : "Hadoop:service=NameNode,name=NameNodeStatus",
    "modelerType" : "org.apache.hadoop.hdfs.server.namenode.NameNode",
    "NNRole" : "NameNode",
    "HostAndPort" : "a1.fyre.ibm.com:8020",
    "SecurityEnabled" : false,
    "LastHATransitionTime" : 1568796935217,
    "BytesWithFutureGenerationStamps" : 0,
    "SlowPeersReport" : null,
    "SlowDisksReport" : null,
    "State" : "active"
  } ]
}
```
If the cluster is Kerberized, the valid Kerberos ticket should be obtained and *curl* --negotiate parameter added to the commandline.<br>
> kinit {obtain Kerberos ticket}<br>
> curl -i --negotiate -u :  http://mdp1:50070/jmx?qry=Hadoop:service=NameNode,name=NameNodeStatus
```
{
  "beans" : [ {
    "name" : "Hadoop:service=NameNode,name=NameNodeStatus",
    "modelerType" : "org.apache.hadoop.hdfs.server.namenode.NameNode",
    "NNRole" : "NameNode",
    "HostAndPort" : "mdp1.sb.com:8020",
    "SecurityEnabled" : true,
    "LastHATransitionTime" : 0,
    "BytesWithFutureGenerationStamps" : 0,
    "SlowPeersReport" : null,
    "SlowDisksReport" : null,
    "State" : "active"
  } ]
}
```
### A simple bash script to discover an active NameNode
```bash
NN1="a1.fyre.ibm.com"
NN2="hurds1.fyre.ibm.com"
PORT=50070

checkstate() {
    local -r host=$1
    curl -# http://$host:$PORT/jmx?qry=Hadoop:service=NameNode,name=NameNodeStatus 2>/dev/null | sed -n 's/\"State" *: *"\(active\|standby\)\"/\1/p'
}

getactive() {
    if [ `checkstate $NN1` == 'active' ]; then echo $NN1; 
      elif [ `checkstate $NN2` == 'active' ]; then echo $NN2; 
        else echo "No active NameNode"
    fi   
}

getactive
```
## Use *hdfs* command.
https://hadoop.apache.org/docs/r2.7.0/hadoop-project-dist/hadoop-hdfs/HDFSCommands.html#haadmin<br>
This command can be executed only localy, on the node belonging to the cluster. <br>
Discover node IDs assigned to the NameNodes.<br>
> vi /etc/hadoop/conf/hdfs-site.xml
```XML

 <property>
      <name>dfs.namenode.http-address.mycluster.nn1</name>
      <value>a1.fyre.ibm.com:50070</value>
    </property>

    <property>
      <name>dfs.namenode.http-address.mycluster.nn2</name>
      <value>hurds1.fyre.ibm.com:50070</value>
    </property>
```
NameNode *a1.fyre.ibm.com* is labelled as **nn1** and *hurds1.fyre.ibm.com* as **nn2**.<br>

> hdfs haadmin -getServiceState nn1
```
active
```
>hdfs haadmin -getServiceState nn2
```
standby
```