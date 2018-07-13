# Hortworks HDP
HDP package consists of a cluster of 4 containers on a host(Servicehost). Ambari server is running on one container(as.ibd) and Ambari agents are running on all the container(as.ibd, ag1.ibd, ag2.ibd, and ag3.ibd). One can manage the container(s) on [CMUI](https://github.com/DCEngines/InstantBigData/wiki/cmui). Nginx container(ibd_nginx) is also running on the host to manage the container hostname resolution. Containers are part of an Overlay network called **ibd**.

Servicehost is part of docker swarm cluster and further one can add a more additional host(s) to docker swarm with Ambari agent container running on the new host. Additional host's container is part of the **ibd** network, enabling the user to add the container to the HDP Cluster using HDP Amabri Manager(AM) UI.

![HDP Architecture Image](https://github.com/DCEngines/BigDataLab/blob/master/bigDataLab_wiki_resource/images/hdp-arch.png)

The user can add maximum 5 additional hosts to docker swarm and can add maximum 5 additional containers to the Cluster from CMUI. 

## /etc/hosts Configuration
User's host should have entries in **/etc/hosts** file to work Ambari web UI properly :
```sh
<Servicehost_IP>  as.ibd ag1.ibd ag2.ibd ag3.ibd
 ```
If the user adds new container through CMUI(ADD Container feature) , then the user has to make the entry in /etc/hosts file for this newly added container, the format is as below:
```sh
<host_ip_where_container_is_running>    <container_host_name>
```  
## Services
Following are the services provided in the HDP Cluster:
1.  HDFS
2.  YARN
3.  MapReduce2
4.  Tez
5.  Hive
6.  HBase
7.  Pig
8.  Sqoop
9.  Oozie
10. ZooKeeper
11. Flume
12. Kafka
13. Spark2
14. Zeppelin Notebook
15. Mahout
16. MongoDB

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