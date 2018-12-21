# Hortworks HDP Spark2
HDP Spark2 package consists of a cluster of 4 containers on a host(Servicehost). Ambari server is running on one container(as.ibd) and Ambari agents are running on all the container(as.ibd, ag1.ibd, ag2.ibd, and ag3.ibd). One can manage the container(s) on [CMUI](https://github.com/DCEngines/InstantBigData/wiki/cmui)
Nginx service is running on the ibd_nginx container for a container name,container ip resolution,this container is usefull to get the access of WEB UIs running inside the container from the user's browser.All Containers are part of an Overlay network called **ibd**.

Further one can add more additional Ambari agent container running on the Servicehost (for more check [Containers section](https://github.com/DCEngines/InstantBigData/wiki/cmui-containers)). Additional container is part of the **ibd** network, enabling the user to add the container to the HDP Cluster using HDP Amabri Manager(AM) UI.

![HDP Architecture Image](https://github.com/DCEngines/InstantBigData/blob/master/wiki_resource/images/hdp-arch.png)

##### Note:User should make sure that each container has unique name in a cluster. If two containers has the same name,then the docker DNS can't uniquely identify the container host.

## /etc/hosts Configuration
User's host should have entries in **/etc/hosts** file to work Ambari web UI properly :
```sh
<Servicehost_IP>  as.ibd ag1.ibd ag2.ibd ag3.ibd
 ```
If the user adds new container through CMUI(ADD Container feature) and if services inside the container has a WEB UI , then the user has to make the entry in /etc/hosts file for this newly added container.This is required for a nginx reverse proxy .The format is as below:

```sh
<Servicehost_IP>    as.ibd ag1.ibd ag2.ibd ag3.ibd <container_host_name>
```  

## HDP Spark2 Configuration Details
### Silver Plan
#### mapred-site.xml	
	mapreduce.map.memory.mb=1536
	mapreduce.map.java.opts=-Xmx2048m
	mapreduce.reduce.memory.mb=3072
	mapreduce.reduce.java.opts=-Xmx2048m
	mapreduce.task.io.sort.mb=512
	
#### yarn-site.xml	
	yarn.scheduler.minimum-allocation-mb=1536
	yarn.scheduler.maximum-allocation-mb=6144
	yarn.nodemanager.resource.memory-mb=6144
	yarn.app.mapreduce.am.resource.mb=1536
	yarn.app.mapreduce.am.command-opts=-Xmx1024m
	
#### tez-site.xml	
	tez.am.resource.memory.mb=3072
	tez.am.java.opts=-Xmx2048m
	tez.runtime.io.sort.mb=512
	
	
#### hive-site.xml	
	hive.tez.container.size=1536
	hive.tez.java.opts=-Xmx1024m
	hive.auto.convert.join.noconditionaltask.size=268435000
	
#### spark2-default.conf	
	spark.executor.memoryOverhead=644mb
	spark.executor.memory=3865mb

### Gold Plan
#### mapred-site.xml	
	mapreduce.map.memory.mb=3584
	mapreduce.map.java.opts=-Xmx2560m
	mapreduce.reduce.memory.mb=3584
	mapreduce.reduce.java.opts=-Xmx2560m
	mapreduce.task.io.sort.mb=1280
	
#### yarn-site.xml	
	yarn.scheduler.minimum-allocation-mb=3584
	yarn.scheduler.maximum-allocation-mb=14336
	yarn.nodemanager.resource.memory-mb=14336
	yarn.app.mapreduce.am.resource.mb=3584
	yarn.app.mapreduce.am.command-opts=-Xmx2560m
	
#### tez-site.xml	
	tez.am.resource.memory.mb=3584
	tez.am.java.opts=-Xmx2560m
	tez.runtime.io.sort.mb=1280
	
#### hive-site.xml	
	hive.tez.container.size=3584
	hive.tez.java.opts=-Xmx2560m
	hive.auto.convert.join.noconditionaltask.size=805306000
	
#### spark2-default.conf	
	spark.yarn.executor.memoryOverhead=1503mb
	spark.executor.memory=9019mb

## Services
Following are the services provided in the HDP Cluster:

| Service | Version |
| --- | --- |
| HDFS | 2.7.3 |
| YARN | 2.7.3 |
| MapReduce2 | 2.7.3 |
| Tez | 0.7.0 |
| Hive | 1.2.1 |
| Pig | 0.16.0 |
| Sqoop | 1.4.6 |
| ZooKeeper | 3.4.6 |
| Flume | 1.5.2 |
| Kafka | 1.0.0 |
| Spark2 |  2.3.0 |
| Zeppelin Notebook | 0.7.3 |

## Servicehost Resource
There are two offering for HDP:
### General Clusters
1. On Silver Plan, Servicehost consist of
   * Storage : 100GB
   * RAM     : 32GB
   * Cores   : 8
2. On Performance Plan, Servicehost consist of
   * Storage : 250GB
   * RAM     : 64GB
   * Cores   : 16
### Extra Storage Clusters
1. On Silver Plan, Servicehost consist of
   * Storage : 500GB
   * RAM     : 32GB
   * Cores   : 8
2. On Performance Plan, Servicehost consist of
   * Storage : 1TB
   * RAM     : 64GB
   * Cores   : 16
