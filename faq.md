# FAQ

### Q) What is InstantBigData?
InstantBigData provides a container based Hadoop big data as a service. We provide single click install ability of popular Big Data Hadoop stacks such as Cloudera CDH and Hortonworks HDP in a Dockerized environment. It comes with an easy to use Container Management UI. A user can manage and administer containers without indulging with complex Docker CLIs. InstantBigData provides a Run-It-Yourself environment and comes with standard and pre-configured Hadoop libraries and packages. A user gets ready to run dev/test environment for doing ad-hoc big data analysis. A user can develop POC(Proof Of Concept) or simply start learning and experimenting with Hadoop.

Refer to [InstantBigData wiki](https://github.com/DCEngines/InstantBigData/wiki) for more information.

### Q) What all I get if I purchase Hortworks HDP package?
HDP package consists of a cluster of 4 containers on a host(Servicehost). Ambari server is running on one container(as.ibd) and Ambari agents are running on all the container(as.ibd, ag1.ibd, ag2.ibd, and ag3.ibd). One can manage the container(s) on CMUI.
 
For more about the package, refer to [InstantBigData wiki](https://github.com/DCEngines/InstantBigData/wiki).

### Q) What `/etc/hosts` configuration to be done when an additional container is added?
If the user adds an additional container, the user has to make the entry in /etc/hosts file for this newly added container to access web UI running on that container, the format is as below:
```sh
<Servicehost_IP>    as.ibd ag1.ibd ag2.ibd ag3.ibd <container_host_name>
```

### Q) What are Container Management UI and its features? 
CM-UI is an easy to use docker container management UI. The web UI allows the user to manage and administer Docker containers.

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

### Q) What is CMUI Credential?
In order to login CMUI, use below credential:
          
          User : admin

          Password : admin@123

### Q) How do I access different services(or container)?
One can access services by going into the container using ssh. On Container section in CMUI, one get the ssh details for each container and run ssh from the local shell and use `root:root@123` credentials.

**For Example**: one can access a container bash by ssh-ing into container as:
```sh    
sh> ssh root@<services_host_ip> -p <port>
```

### Q) What are the Resource Plans for Hortwork HDP 2.6.1.5 package?
* For ServiceHost, there are two offering 
  1. On Basic Plan, Servicehost consist of
     * Storage : 500GB
     * RAM : 64GB
     * Cores : 16
  2. On Performance Plan, Servicehost consist of
     * Storage : 1TB
     * RAM : 128GB
     * Cores : 32

### Q) What are the Resource Plans for Cloudera CDH 5.14 package?
* For ServiceHost, there are two offering 
  1. On Basic Plan, Servicehost consist of
     * Storage : 500GB
     * RAM : 64GB
     * Cores : 16
  2. On Performance Plan, Servicehost consist of
     * Storage : 1TB
     * RAM : 128GB
     * Cores : 32
    
### Q) What are the Resource Plans for Hortwork HDP 2.6.1.5 Spark2 and HDP 2.6.1.5 Hive packages?
* Searvicehost, there are two offering
  1. Basic Plan consist of
     * Storage : 250GB
     * RAM : 32GB
     * Cores : 8
  2. Performance Plan consist of
     * Storage : 250GB
     * RAM : 64GB
     * Cores : 16

### Q) What is the provisioning time of InstantBigData packages?
5 to 10 minutes time. The cluster comes pre-deployed, pre-configured. 

### Q) Where are the Sample Applications? How do I run them?
There are few [sample apps](https://github.com/DCEngines/InstantBigData) available as part of the package. Each sample app has README that describes the app in detail.
  
### Q) Why is InstantBigData is built on Docker containers?
For those who are new to containers, it's an operating-system-level virtualization method. Containers have self-contained execution environments-- with their own, isolated CPU, memory, block I/O, and network resources--that share the kernel of the host operating system. Since the kernel of the host operating system is shared, containers are lightweight compared to virtual machines. Each service runs as an isolated Linux system on the docker host. Containers make the cluster deployment and management much easy and hassle-free. For more details about docker container, please visit https://docs.docker.com/


### Q) Are there any resources for support?
Following are the support resources: -
* InstantBigData Wiki
* Sample Applications 
* Videos
* Slack Group
* Support Mail

For more, please visit [InstantBigData wiki](https://github.com/DCEngines/InstantBigData/wiki).

### Q) How to resolve frequent disconnectivity of VPN?
There can various reason for disconnectivity of VPN. Some of them are:
1. If you are getting below message in the Openvpn logs
 
   `"openvpn [SV4ServerCert] Inactivity timeout (--ping-restart), restarting"`
   
   That means network bandwidth is low so it is getting disconnected after the inactive timeout. For this issue,    increase the Keepalive parameters in the Openvpn client file(.ovpn file). Add below line in the Openvpn client file  

   > keepalive 60 600

2. Running two Openvpn clients on the same machine. make sure the that you been connected with only one VPN.

### Q) What happen when you stop/start a container?
Once a container is stopped, one cannot access the container and service that was running inside it. But data stored in the earlier run will persist i.e, data won’t be lost when the container is stopped.
 
### Q) How do I ssh into any container?
CMUI provide the ssh details for each container. One can ssh into the container by running following command:
```sh
    sh> ssh root@<services_host_ip> -p <container-ssh-port>
```
#### Note: Ssh credentials for all containers are same:
           userName: root
           Password: root@123

### Q) Why it takes some time to access the services after Start of the host(s)?
After every restart, the system tries to start all containers and services inside containers. So it may take some time (4 or 5 min) to resume the services.

### Q) What is Cloudera package(s) that InstantBigData is providing?
Cloudera package(s) consists of a cluster of 4 containers on a host(Servicehost). Cloudera server is running on one container(cm.ibd) and Cloudera agents are running on all the container(cm.ibd, sn1.ibd, sn2.ibd, and sn3.ibd). One can manage the container(s) on CMUI. 
One can also start additional services as separate containers apart from the services provided by Cloudera. To know more, check out the InstantBigData Wiki.
 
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
You can lower the number of resources used by each service by going to the configuration tab and changing it no the Manager UI.

Ideally, you should only run the services you require. This would avoid resource crunch problems.

### Q) How to add new container to cluster ?
Go to `Contianers` section in CMUI. CLick the `Add Container` button. It will ask for `name` for the new container and after clicking the `Deploy the Container`, it will create new container which one can add to the cluster from the Cluster Manager(CDH or HDP).

##### Note:User should make sure that each container has unique name in a cluster. If two containers has the same name,then the docker DNS can't uniquely identify the container host.

### Q) Why container's names should be unique in the cluster?
If two containers are with same name, it will be difficult to docker to dns to those containers.

### Q) What kind of technical support does InstantBigData provide?
The clusters provided are provisioned within 5-10 minutes and come pre-confgured. You can start using the cluster the moment its provisioned and started. In case you need technical support, you can ask for help at InstantBigData slack or at our support mail id ([Ask for help](https://github.com/DCEngines/InstantBigData/wiki#ask-for-help)). Our support is limited to issues such as inability to access a cluster or problems during the provisioning of a cluster. We do not provide technical support for BigData Tools like CDH, HDP or Hadoop software(s).

### Q) How to access the cluster (i.e stack) from a remote host?
Pull the code from a https://github.com/DCEngines/InstantBigData. Go to "InstantBigData" And execute the following command to start the container on a workstation/landing VM. The user has to access the cluster from a landing VM container only.

Command: "./InstantBigData/SetUpWorkstationConainer.sh /root/Workstation 10.0.7.49 23"

Command Format: ./InstantBigData/SetUpWorkstationConainer.sh user_directory_path ssh_port_number .

user_directory_path: This is the path on a landing VM which user wants to access inside the container, this location contains the user specific data like his scripts.  

ssh_port_number: This will be the mapped port number for the 22 port of a container, this port number can be 

used to login into the workstation container. 
After creating the container successfully, it prints the  command to ssh inside the container as below :

ssh -p 23 root@$192.168.1.2

Password is root@123

IBD Dataset will be accessible at "/root/datasets" this path inside a container.