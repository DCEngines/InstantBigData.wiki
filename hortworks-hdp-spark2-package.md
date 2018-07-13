# Hortworks HDP Spark2
HDP Spark2 package consists of a cluster of 4 containers on a host(Servicehost). Ambari server is running on one container(as.ibd) and Ambari agents are running on all the container(as.ibd, ag1.ibd, ag2.ibd, and ag3.ibd). One can manage the container(s) on [CMUI](https://github.com/DCEngines/InstantBigData/wiki/cmui). Nginx container(ibd_nginx) is also running on the host to manage the container hostname resolution. Containers are part of an Overlay network called **ibd**.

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
6.  Pig
7.  Sqoop
8.  ZooKeeper
9.  Flume
10. Kafka
11. Spark2
12. Zeppelin Notebook 

## Servicehost Resource
There are two offering for HDP:
1. On Basic Plan, Servicehost consist of
   * Storage : 250GB
   * RAM     : 32GB
   * Cores   : 8
2. On Performance Plan, Servicehost consist of
   * Storage : 250GB
   * RAM     : 64GB
   * Cores   : 16

## Additional Host Resource
New Host consist of
* Storage : 250GB
* RAM     : 2GB
* Cores   : 2