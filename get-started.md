# Get Started

## Post Installation Checklist
**Please follow these steps before accessing any service. These are the post installation configuration steps that one has to do for accessing the InstantBigData services**

### 1. VPN Connection
A user will be provided with VPN config file(s) to connect to the Servicehost. 

Please refer to [How to Access InstantBigData via VPN](https://github.com/DCEngines/InstantBigData/wiki/vpn) page for steps to connect the service host via VPN.

### 2. Add entries to /etc/hosts file on client machine.
User's host should have host entries in **/etc/hosts** file to work with Service(s) properly :

For example, in cloudera CDH, enter below entries in client machine **/etc/hosts** file.

```sh
<Servicehost_IP>  cm.ibd sn1.ibd sn2.ibd sn3.ibd
 ```
and
in case of HDP, add below entries to **/etc/hosts** file.

```sh
<Servicehost_IP>  as.ibd ag1.ibd ag2.ibd ag3.ibd
```

### 3. User Workstation
User Workstation is an additional host provided to the user besides Servicehost which user can use to keep personal  datasets/source code etc. In addition to this some sample dataset is also provided by InstantBigData. One can access the workstation by ssh.
```sh
sh> ssh root@<work_node_ip> -p 22
``` 
#### A. Create User Workstation Container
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

## How to Access different hadoop Services

### 1. Access Container Management User Interface(CMUI)
One can access the CMUI using the below URL.
```
http://<Servicehost_ip>:9000
```
**NOTE:** In order to login CMUI, use below credentials:
          
          User : admin
          Password : admin@123

For more info, please refer to [Container Management User Interface(CMUI)](https://github.com/DCEngines/InstantBigData/wiki/cmui) Page.

### 2. Access Cloudera/Ambari Container(s)
One can also access hadoop services by going inside the hadoop servicehost containers via ssh. On the Container section in CMUI, you can get the ssh details to access each serviceHost container. 
Below are default ssh credentials.

          User : root
          Password : root@123

```sh    
sh> ssh root@<service_host_ip> -p <port>
```

### 3. Access Service Manager UI
![CMUI Service View Image](https://github.com/DCEngines/InstantBigData/blob/master/wiki_resource/images/service-view.png)
Click the Service view link provided in CM-UI to go to HDP Manager UI or CDH Manager UI.


**NOTE:** 
1. In order to login Manager UI, use below credentials:
          
          User : admin
          Password : admin

2. After every start of cluster, It takes few minutes (max 5-8 mins) for all services to reach RUNNING state. But user can manually restart all services from Service Manager (Ambari or Cloudera) UI. Refer to Cloudera Manager or Ambari administrative manual on how-to-do the same.
