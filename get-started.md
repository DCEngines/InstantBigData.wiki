# Get Started

## Post Installation CheckList
**Please follow these steps before accessing any service. These are the post installation configuration steps that one has to do for accessing the InstantBigData services**

### 1. VPN Connection
A user will be provided with VPN config file(s) to connect to the Servicehost.

Please refer to [How to Access InstantBigData via VPN](https://github.com/DCEngines/InstantBigData/wiki/vpn) page for vpn connection.

### 2. Add /etc/hosts Configuration
User's host should have entries in **/etc/hosts** file to work with Service(s) properly :

For example, in cloudera CDH, user have to enter below entries in his/her  localhost **/etc/hosts** file.

```sh
<Servicehost_IP>  cm.ibd sn1.ibd sn2.ibd sn3.ibd
 ```
and
in case of HDP, user have to enter below entries in his/her localhost **/etc/hosts** file.

```sh
<Servicehost_IP>  as.ibd ag1.ibd ag2.ibd ag3.ibd
```
### 3. Create User Workstation Container
Pull the code from a https://github.com/DCEngines/InstantBigData. Go to "InstantBigData" And execute the following command to start the container on the user workstation. The user has to access the cluster only from the user workstation.

> Format: ./SetUpWorkstationConainer.sh <local_user_home> <container_name> <ssh_port_number> .

Example:

```sh
sh> "./SetUpWorkstationConainer.sh /root/Workstation workstation 23"
```

* user_directory_path: This is the path on the user workstation, which user wants to access inside the container. User can keep his scripts/source code or personal data in this directory.  

* container_name: name of container.

* ssh_port_number: ssh port on the workstation host.
 
After creating the container successfully, it prints the  command to ssh inside the container as below.

```sh
ssh -p 23 root@$<worstation-host>
```
Password is root@123

## How to Access Services

### 1. Access Container Management User Interface(CMUI)
One can access the CMUI using the below URL.
```
http://<Servicehost_ip>:9000
```
**NOTE:** In order to login CMUI, use below credentials:
          
          User : admin

          Password : admin@123

For more info, please refer [Container Management User Interface(CMUI)](https://github.com/DCEngines/InstantBigData/wiki/cmui) Page.

### 2. Access Cloudera/Ambari Container(s)
One can access services by going into the container using ssh. On the Container section in CMUI, one get the ssh details for each container and run ssh from the local shell and use `root:root@123` credentials.

**For Example**: one can access a container bash by ssh-ing into container as:
```sh    
sh> ssh root@<service_host_ip> -p <port>
```

### 3. Access Service Manager UI
![CMUI Service View Image](https://github.com/DCEngines/InstantBigData/blob/master/wiki_resource/images/service-view.png)
Click the Service view link provided in CMUI to go to HDP Manager UI or CDH Manager UI.


**NOTE:** 
1. In order to login Manager UI, use below credentials:
          
          User : admin

          Password : admin

2. After every start of cluster, It takes some time(2-10mins) to start all services. But user can start all services from Service Manager (Ambari or Cloudera) UI.

## 4. Access User Workstation
User Workstation is additional host provided to the user besides Servicehost where one can put its apps or datasets apart from the dataset provided by InstantBigData. One can access the workstation by ssh.
```sh
sh> ssh root@<work_node_ip> -p 22
``` 