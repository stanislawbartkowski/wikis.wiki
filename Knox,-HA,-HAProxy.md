## Introduction
Apache Knox Gateway [link](https://docs.cloudera.com/HDPDocuments/HDP3/HDP-3.1.4/security-overview/content/apache_knox_gateway_overview.html) does not come with HA solution ready to use. It is possible to install more than one Knox server. But the client software should specify the hostname of the Knox server is going to connect to and in case of the failure, the client should be manually switched to another Knox server. But there is easy way to overcome this problem.
## Solution
The solution is [HAProxy](https://en.wikipedia.org/wiki/HAProxy). Install more than one Knox servers and between the client software and the Hadoop cluster position HAProxy server. HAProxy not only resolves automatic failover issue but also provides the load balancer service allowing spreading requests across multiple Knox Getaways in case of heavy traffic.
## Docker HAProxy
The easiest way is to use Docker [HAProxy](https://hub.docker.com/_/haproxy/). <br>
### Prepare Dockerfile
```
FROM haproxy:1.7
COPY haproxy.cfg /usr/local/etc/haproxy/haproxy.cfg
```
### Prepare haproxy.cfg
The Knox service is enabled for HTTPS protocol, so the HAProxy should be configured as [SSL Pass-Through](https://serversforhackers.com/c/using-ssl-certificates-with-haproxy).
```
global
        daemon
        maxconn 1024
        pidfile /var/run/haproxy.pid

defaults
        balance roundrobin
        timeout client 60s
        timeout connect 60s
        timeout server 60s

#---------------------------------------------------------------------
# round robin balancing between Knox Gateways
#---------------------------------------------------------------------

frontend knox_ha
    bind *:8443
    mode tcp
    default_backend knox_ha

backend knox_ha
    balance roundrobin
    mode tcp
    server <hostname 1> <Knox host IP 1>:8443  check
    server <hostname 2> <Knox host IP 2>:8443  check
```
### Build Docker image
> docker build -t my-haproxy .
### Run Docker container
> docker run -p 8443:8443 -d --name my-haproxy my-haproxy
### Reach Knox Gateway through HAProxy
>  curl -i -k -X GET "https://\<docker host\>:8443/gateway/default/webhdfs/v1/?op=LISTSTATUS"<br>
<br>
HAProxy is at your service.

## Test