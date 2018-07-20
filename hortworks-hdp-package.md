# Hortworks HDP
HDP package consists of a cluster of 4 containers on a host(Servicehost). Ambari server is running on one container(as.ibd) and Ambari agents are running on all the container(as.ibd, ag1.ibd, ag2.ibd, and ag3.ibd). One can manage the container(s) on [CMUI](https://github.com/DCEngines/InstantBigData/wiki/cmui). Nginx container(ibd_nginx) is also running on the host to manage the container hostname resolution. Containers are part of an Overlay network called **ibd**.

Servicehost is part of docker swarm cluster and further one can add a more additional host(s) to docker swarm with Ambari agent container running on the new host. Additional host's container is part of the **ibd** network, enabling the user to add the container to the HDP Cluster using HDP Amabri Manager(AM) UI.

![HDP Architecture Image](https://github.com/DCEngines/BigDataLab/blob/master/bigDataLab_wiki_resource/images/hdp-arch.png)

The user can add maximum 5 additional hosts to docker swarm and can add maximum 5 additional containers to the Cluster from CMUI. 

##### Note: User make sure each container has unique name. If two containers are with same name, it will be difficult to docker to dns to those containers.

## /etc/hosts Configuration
User's host should have entries in **/etc/hosts** file to work Ambari web UI properly :
```sh
<Servicehost_IP>  as.ibd ag1.ibd ag2.ibd ag3.ibd
 ```
If the user adds new container through CMUI(ADD Container feature) and if services inside the container has a WEB UI , then the user has to make the entry in /etc/hosts file for this newly added container , the format is as below:
```sh
<Servicehost_IP>    as.ibd ag1.ibd ag2.ibd ag3.ibd <container_host_name>
```  
## Services
Following are the services provided in the HDP Cluster:

| Service |  Version |  
| --- | --- |
| HDFS | 2.7.3 |
| YARN | 2.7.3 |
| MapReduce2 | 2.7.3 |
| Tez | 0.7.0 |
| Hive | 1.2.1 |
| HBase | 1.1.2 |
| Pig | 0.16.0 |
| Sqoop | 1.4.6 |
| Oozie | 4.2.0 |
| ZooKeeper | 3.4.6 |
| Flume | 1.5.2 |
| Kafka | 1.0.0 |
| Spark2 | 2.3.0 |
| Zeppelin Notebook | 0.7.3 |
| Mahout | 0.9.0 |
| MongoDB | 3.2 |

## Servicehost Resource
There are two offering for HDP:
1. On Basic Plan, Servicehost consist of
   * Storage : 500GB
   * RAM     : 64GB
   * Cores   : 16
2. On Performance Plan, Servicehost consist of
   * Storage : 1TB
   * RAM     : 128GB
   * Cores   : 32

## Additional Host Resource
There are two offering for HDP additional new host:
1. Basic Plan consist of
   * Storage : 500GB
   * RAM     : 2GB
   * Cores   : 2
2. Performance Plan consist of
   * Storage : 1TB
   * RAM     : 2GB
   * Cores   : 2