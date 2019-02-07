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
User Workstation is an additional host provided to the user besides Servicehost which user can use to keep personal datasets/source code etc. In addition to this some sample dataset is also provided by InstantBigData. One can access the workstation by ssh.We have provided Cloudera Distribution of Hadoop(CDH) jars and also installed Hortonworks Data Platform(HDP) client binaries on workstation container.So using this we can access and use CDH and HDP services for workstation container also.But to do so we need to do proper configrations of all CDH and HDP enviornment variables as well as configration files. 

User can login into workstation container by using following:
Firstly login to desktop machine and then do ssh using following command:
 
ssh root@10.0.7.253 -p 23

**password:**root@123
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
