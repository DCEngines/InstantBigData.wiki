# Cloudera CDH 
CDH package consists of a cluster of 4 containers on a host(Servicehost). Cloudera server is running on one container(cm.ibd) and Cloudera agents are running on all the container(cm.ibd, sn1.ibd, sn2.ibd, and sn3.ibd). One can manage the container(s) on [CMUI](https://github.com/DCEngines/InstantBigData/wiki/cmui).

Nginx service is running on the ibd_nginx container for a container name,container ip resolution,this container is usefull to get the access of WEB UIs running inside the container from the user's browser.All Containers are part of an Overlay network called **ibd**.

Servicehost is part of docker swarm cluster and further one can add a more additional host(s) to docker swarm with Cloudera agent container running on the new host. Additional host's container is part of the **ibd** network, enabling the user to add the container to the Cloudera Cluster using Cloudera Manager(CM) UI.

![CDH Architecture Image](https://github.com/DCEngines/BigDataLab/blob/master/bigDataLab_wiki_resource/images/cdh-arch.png)

An user can add maximum 5 additional hosts to docker swarm and can add maximum 5 additional containers to the Cluster from CMUI.


##### Note:User should make sure that each container has unique name in a cluster. If two containers has the same name,then the docker DNS can't uniquely identify the container host.

## /etc/hosts Configuration
User's host should have entries in **/etc/hosts** file to work Cloudera web UI properly :
```sh
<Servicehost_IP>  cm.ibd sn1.ibd sn2.ibd sn3.ibd
 ```
If the user adds new container through CMUI(ADD Container feature) and if services inside the container has a WEB UI , then the user has to make the entry in /etc/hosts file for this newly added container , the format is as below:
```sh
<Servicehost_IP>    as.ibd ag1.ibd ag2.ibd ag3.ibd <container_host_name>
```  

## CDH Configuration Details
### Basic Plan
#### mapred-site.xml
	mapreduce.map.memory.mb=3072
	mapreduce.map.java.opts=-Xmx2048m
	mapreduce.reduce.memory.mb=3072
	mapreduce.reduce.java.opts=-Xmx2048m
	mapreduce.task.io.sort.mb=1024
	
#### yarn-site.xml	
	yarn.scheduler.minimum-allocation-mb=3072
	yarn.scheduler.maximum-allocation-mb=12288
	yarn.nodemanager.resource.memory-mb=12288
	yarn.app.mapreduce.am.resource.mb=3072
	yarn.app.mapreduce.am.command-opts=-Xmx2048m
	
#### tez-site.xml	
	tez.am.resource.memory.mb=3072
	tez.am.java.opts=-Xmx2048m
	tez.runtime.io.sort.mb=1024
	
#### hive-site.xml	
	hive.tez.container.size=3072
	hive.tez.java.opts=-Xmx2048m
	hive.auto.convert.join.noconditionaltask.size=671088000 

#### spark-default.conf
	spark.yarn.executor.memoryOverhead=1228mb
	spark.executor.memory=7332mb       

### Performance Plan
#### mapred-site.xml
	mapreduce.map.memory.mb=7168
	mapreduce.map.java.opts=-Xmx5120m
	mapreduce.reduce.memory.mb=7168
	mapreduce.reduce.java.opts=-Xmx5120m
	mapreduce.task.io.sort.mb=1792
	
#### yarn-site.xml	
	yarn.scheduler.minimum-allocation-mb=7168
	yarn.scheduler.maximum-allocation-mb=28672
	yarn.nodemanager.resource.memory-mb=28672
	yarn.app.mapreduce.am.resource.mb=7168
	yarn.app.mapreduce.am.command-opts=-Xmx5120m
	
#### tez-site.xml	
	tez.am.resource.memory.mb=7168
	tez.am.java.opts=-Xmx5120m
	tez.runtime.io.sort.mb=1792
	
#### hive-site.xml	
	hive.tez.container.size=7168
	hive.tez.java.opts=-Xmx5120m
	hive.auto.convert.join.noconditionaltask.size=1610612000

#### spark-default.conf
	spark.yarn.executor.memoryOverhead=2867mb
	spark.executor.memory=17203mb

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
   * RAM     : 4GB
   * Cores   : 2
2. Performance Plan consist of
   * Storage : 1TB
   * RAM     : 4GB
   * Cores   : 2