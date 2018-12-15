# Get Started

## 1. Choose Package
> TBD (steps in VM lab UI where it will purchase the package)

## 2. VPN Connection
A user will be provided with VPN config file(s) to connect to the Servicehost.

Please refer to [How to Access InstantBigData via VPN](https://github.com/DCEngines/InstantBigData/wiki/vpn) page for vpn connection.

## 3. Add /etc/hosts Configuration
User's host should have entries in **/etc/hosts** file to work with Service(s) properly :

For example, in cloudera CDH, user have to enter below entries in his/her  localhost **/etc/hosts** file.

```sh
<Servicehost_IP>  cm.ibd sn1.ibd sn2.ibd sn3.ibd
 ```
## 4. Access CMUI
One can access the CMUI using the below URL.
```
http://<Servicehost_ip>:9000
```
**NOTE:** In order to login CMUI, use below credentials:
          
          User : admin

          Password : admin@123

For more info, please refer [Container Management User Interface(CMUI)](https://github.com/DCEngines/InstantBigData/wiki/cmui) Page.

## 5. Access Container
One can access services by going into the container using ssh. On the Container section in CMUI, one get the ssh details for each container and run ssh from the local shell and use `root:root@123` credentials.

**For Example**: one can access a container bash by ssh-ing into container as:
```sh    
sh> ssh root@<service_host_ip> -p <port>
```

## 6. Access Service Manager UI
Click the Service view link provided in CMUI to go to HDP Manager UI or CDH Manager UI.

![CMUI Service View Image](https://github.com/DCEngines/BigDataLab/blob/master/bigDataLab_wiki_resource/images/service-view.png)

## 7. Access User Workstation
User Workstation is additional host provided to the user besides Servicehost where one can put its apps or datasets apart from the dataset provided by InstantBigData(Yeah! we are also providing some datasets).
One can access the workstation by ssh-ing into Work node.
```sh
sh> ssh root@<work_node_ip> -p 22
``` 