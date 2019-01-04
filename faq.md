# FAQ

### Q) What is InstantBigData?
InstantBigData provides Hadoop big data as a service deployed using docker containers. We provide single click install ability for the most popular Big Data Hadoop stacks such as Cloudera CDH and Hortonworks HDP in a 'Dockerized' environment. It comes with an easy to use Container Management graphical user interface. A user can manage and administer containers without knowing Docker CLIs. InstantBigData provides a Run-It-Yourself environment and comes with standard, pre-configured Hadoop libraries and packages. The setup is ideal as dev/test environment,for doing quick POCs for learning and experimenting with Hadoop.

Refer [InstantBigData wiki](https://github.com/DCEngines/InstantBigData/wiki) for more information.

### Q) What all I get with the Hortonworks (HDP) package?
HDP package consists of a cluster of 4 containers on a single host aka Servicehost with Ambari server running on one of the containers (as.ibd) and Ambari agents on the rest (ag1.ibd, ag2.ibd, and ag3.ibd). One can manage the container(s) via portainer CMUI. In addition to this you also get a user workstation (additional host) which has pre-deployed sample big-data set. User can spawn a container on the user workstation, using the script provided, to access hadoop applications. 
 
For more information about the HDP package, refer to [InstantBigData wiki](https://github.com/DCEngines/InstantBigData/wiki).

### Q) What all I get with the cloudera (CDH) package?
Cloudera package(s) consists of a cluster of 4 containers running on the Servicehost. Cloudera server is running on one container(cm.ibd) and Cloudera agents are running on all the container(cm.ibd, sn1.ibd, sn2.ibd, and sn3.ibd). One can manage the container(s) on CMUI. In addition to this you also get a user workstation (additional host) which has pre-deployed sample big-data set. User can spawn a container on the user workstation, using the script provided, to access hadoop applications. 

### Q) What are the /etc/hosts file entries to be added when an additional container is added?
To resolve the container names, user needs to make corresponding entries in the local /etc/hosts file (on the client machine used to access hadoop cluster). As and when user adds more containers, hostname resolution entry for each newly added container must be added to the local /etc/hosts file. For eg. in case of HDP cluster, following entries must be added to the /etc/hosts file of the user machine.
```sh
<Servicehost_IP>    as.ibd ag1.ibd ag2.ibd ag3.ibd <container_host_name>
```
In case of CDH cluster, the /etc/hosts file must have following entry.
```sh
<Servicehost_IP>    cm.ibd sn1.ibd sn2.ibd sn3.ibd <container_host_name>
```

### Q) What is the ServiceHost?
 All IBD setups have hadoop services running as docker containers on a single server host. We call this server host as ServiceHost. For eg. in case of HDP, spark and Hive clusters the ServiceHost has 4 containers running (as.ibd, ag1.ibd, ag2.ibd, ag3.ibd). In case of CDH cluster, the containers are cm.ibd, sn1.ibd, sn2.ibd, sn3.ibd

### Q) What is the Container Management UI ? 
CM-UI is an easy to use docker container management UI. This web UI allows the user to manage and administer Docker containers.

### Q) Which services come pre-configured with the Hortworks HDP 2.6.1.5 package?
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

### Q) Which services come pre-configured with the Hortworks HDP 2.6.1.5 Spark2 package?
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


### Q) Which services come pre-configured with the Hortworks HDP 2.6.1.5 Hive package?
| Service | Version |
| --- | --- |
| HDFS | 2.7.3 |
| YARN | 2.7.3 |
| MapReduce2 | 2.7.3 |
| Tez | 0.7.0 |
| Hive | 1.2.1 |
| Pig | 0.16.0 |
| ZooKeeper | 3.4.6 |

### Q) Which services come pre-configured with the Cloudera CDH 5.14 package?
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

### Q) What are the Credentials to access CM-UI (Portainer)?
          
          User : admin

          Password : admin@123

### Q) How do I access different containers on the service host?
Using ssh. On Container section in CMUI, one can get the ssh details for each container. Invoke ssh from the local shell and use `root:root@123` credentials.

**For Example**: 
```sh    
sh> ssh root@<services_host_ip> -p <port>
```

### Q) What is the provisioning time of InstantBigData packages?
5 to 10 minutes. 

### Q) Where are the Sample Applications? How do I run them?
There are a few [sample apps](https://github.com/DCEngines/InstantBigData) available as part of the package. Each sample app has README that describes the app in detail.
  
### Q) Why is InstantBigData is built on Docker containers?
For those who are new to containers, it's an operating-system-level virtualization method. Containers have self-contained execution environments-- with their own, isolated CPU, memory, block I/O, and network resources--that share the kernel of the host operating system. Since the kernel of the host operating system is shared, containers are lightweight compared to virtual machines. Each service runs as an isolated Linux system on the docker host. Containers make the cluster deployment and management much easy and hassle-free. For more details about docker container, please visit https://docs.docker.com/

### Q) Are there any reference material available?
We offer plenty of reading material, sample apps and videos
* InstantBigData Wiki: https://github.com/DCEngines/InstantBigData/wiki
* Sample Applications: https://github.com/DCEngines/InstantBigData  

For reporting infrastructure related issues please use our slack channel instantbigdata.slack.com or email us at support@instantbigdata.io

### Q) My VPN client keeps getting disconnected. What should I do?
There can be several reasons for VPN getting disconnected. 
1. Open your openvpn log file, if you see below message in the openvpn client log
 
   `"openvpn [SV4ServerCert] Inactivity timeout (--ping-restart), restarting"`
   
   This means network bandwidth is low, hence the client connection gets disconnected after an inactivity timeout. To resolve this issue, simply increase the Keepalive parameter in the openvpn client file (File extension: .ovpn). Add below line in the Openvpn client file  

   > keepalive 60 600

2. Running two openvpn clients on the same machine can also cause existing client connection to disconnect, hence ensure that you have only one VPN client active at a time.

### Q) If I stop the container or service host, does existing data get lost?
We "persist" all cluster data so stopping a container or servicehost or user workstation doesnt result in any data loss.
 
### Q) How do I ssh into any container?
CMUI provide the ssh details for each container. One can ssh into the container by running following command:
```sh
    sh> ssh root@<services_host_ip> -p <container-ssh-port>
```
#### Note: Ssh credentials for all containers are same:
           userName: root
           Password: root@123

### Q) If restarting the service host, do I have to manually start each individual container as well?
After every restart, the system automatically restarts all containers and hadoop services. It may take some time though,4 or 5 min, for all containers to get restarted.

 
### Q) Why I am getting “java.lang.ClassNotFoundException:$iwC$” error in spark-shell?
Spark applications normally send their compiled code as jar files to the executors. This way the function that you map is present on the executors. The situation is more tricky in spark-shell. It has to compile and broadcast the code for your every line interactively. There is not even a class you're operating inside. It creates these fake $$iwC$$ classes to solve this. Normally this works out well, but you may have hit a spark-shell bug.

You can try to work around it by putting your code inside a class in spark-shell:

Change this 
 > val result = rdd.map(x => 1)

to this 
> object Obj { val mapper = { x: String => 1 } } val result = rdd.map(Obj.mapper)

But it is probably safest to implement your code as an application instead of just writing it in spark-shell.

Reference - https://stackoverflow.com/questions/34218114/why-the-map-function-of-sc-cassandratabletest-users-selectusername-ca

### Q) How to resolve resource crunch errors?
You can lower the number of resources used by each service by going to the configuration tab and changing it in the cluster Manager UI (Ambari or ClouderaManager UI - as applicable).
Ideally, you should only run the services you require. This would avoid resource crunch problems.

### Q) How to add a new container to the cluster to run new cluster "Roles"?
Go to `Contianers` section in CMUI. Click the `Add Container` button. It will ask for `name` for the new container and after clicking the `Deploy the Container`, it will create the new container. Now add the container to the cluster from the Cluster Manager UI(Ambari or ClouderaManager).

##### Note:Ensure that each container has a unique name.

### Q) What kind of technical support is available?
For technical support, you can use InstantBigData slack channel or use support email ([Ask for help](https://github.com/DCEngines/InstantBigData/wiki#ask-for-help)). Please note that our support is limited to infrastructure issues such as inability to access the cluster or problems during the provisioning of a cluster. We do not provide technical support for any BigData software.

### Q) How to access the cluster (i.e stack) from user workstation ?
The user workstation, by default, is not in the same private network (docker overlay network) as the hadoop cluster (Please note that Hadoop cluster runs in an independent docker overlay network). Hence user needs to create a docker container which is part of the hadoop cluster's private network to access hadoop services (like hive, hbase, spark etc) without using additional proxy. Follow below simple steps to add a container and use it for accessing hadoop services 
1) ssh to user workstation
2) Pull the code from a https://github.com/DCEngines/InstantBigData. 
3) Go to "InstantBigData" directory and execute the following command to start the container. 

> Format: ./SetUpWorkstationConainer.sh <user_directory_path> <container_name> <ssh_port_number> .

* user_directory_path: This is the path on the user workstation, which user wants to access inside the container. User can keep his scripts/source code or personal data in this directory.  

* container_name: name to be assigned to the container.

* ssh_port_number: Mapped ssh port on the workstation host. 

Example:

```sh
sh> "./SetUpWorkstationConainer.sh /root/Workstation workstation 23"
ssh -p 23 root@<worstation-host-ip>
```
 
The command output also prints ssh command outline. On how to ssh inside the newly created container directly from the client host (like the user laptop) via VPN. 
Password is root@123

> IBD Dataset will be accessible at "/root/datasets" inside the container.

### Q) Ambari UI or Cloudera UI showing all services stopped when I start my cluster?
After every start of cluster, It takes few minutes (max 5-8 mins) for all services to reach RUNNING state. But user can manually restart all services from Service Manager (Ambari or Cloudera) UI. Refer to Cloudera Manager or Ambari administrative manual on how-to-do the same.
