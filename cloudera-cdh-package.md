# Cloudera CDH 
CDH package consists of a cluster of 4 containers on a host(Servicehost). Cloudera server is running on one container(cm.ibd) and Cloudera agents are running on all the container(cm.ibd, sn1.ibd, sn2.ibd, and sn3.ibd). One can manage the container(s) on [CMUI](https://github.com/DCEngines/InstantBigData/wiki/cmui). Nginx container(ibd_nginx) is also running on the host to manage the container hostname resolution. Containers are part of an Overlay network called **ibd**.

Servicehost is part of docker swarm cluster and further one can add a more additional host(s) to docker swarm with Cloudera agent container running on the new host. Additional host's container is part of the **ibd** network, enabling the user to add the container to the Cloudera Cluster using Cloudera Manager(CM) UI.

![CDH Architecture Image](https://github.com/DCEngines/BigDataLab/blob/master/bigDataLab_wiki_resource/images/cdh-arch.png)

The user can add maximum 5 additional hosts to docker swarm and can add maximum 5 additional containers to the Cluster from CMUI.


##### Note: User make sure each container has unique name. If two containers are with same name, it will be difficult to docker to dns to those containers.

## /etc/hosts Configuration
User's host should have entries in **/etc/hosts** file to work Cloudera web UI properly :
```sh
<Servicehost_IP>  cm.ibd sn1.ibd sn2.ibd sn3.ibd
 ```
If the user adds new container through CMUI(ADD Container feature) and if services inside the container has a WEB UI , then the user has to make the entry in /etc/hosts file for this newly added container , the format is as below:
```sh
<Servicehost_IP>    as.ibd ag1.ibd ag2.ibd ag3.ibd <container_host_name>
```  
## Services
Following are the services provided in the Cloudera CDH Cluster:

| Service | Version |
| --- | --- |
| HBASE | 1.2.0 |
| HDFS | 2.6.0 | 
| HIVE | 1.1.0 |
| HUE | 3.9.0 |
| OOZIE | 4.1.0 |
| SPARK | 1.6.0|
| YARN | 2.6.0 |
| ZOOKEEPER | 3.4.5 |

## Servicehost Resource
There are two offering for Cloudera CDH:
1. On Basic Plan, Servicehost consist of
   * Storage : 500GB
   * RAM     : 64GB
   * Cores   : 16
2. On Performance Plan, Servicehost consist of
   * Storage : 1TB
   * RAM     : 128GB
   * Cores   : 32

## Additional Host Resource
There are two offering for Cloudera CDH additional new host:
1. Basic Plan consist of
   * Storage : 500GB
   * RAM     : 2GB
   * Cores   : 2
2. Performance Plan consist of
   * Storage : 1TB
   * RAM     : 2GB
   * Cores   : 2