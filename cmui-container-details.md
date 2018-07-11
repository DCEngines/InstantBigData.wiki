# Container Details

![CMUI Container Details Image](https://github.com/DCEngines/BigDataLab/blob/master/bigDataLab_wiki_resource/images/container-details.png)

One can click to any container on Containers List, get details of a container and can perform additional operations. 

Following are sections of Container details:
* **Actions:** 
  * **Start:** Start one or more stopped containers.
  * **Stop:** Stop one or more running containers.
  * **Restart:** Restart one or more containers.
* **Container status:**
  * **ID:** Container id.
  * **Name:** Name of the container.
  * **Status:** Status of the container.
  * **Created:** Time when container created.
  * **Finished:** Time when container stopped or killed.
  * **Stats:** Display a live stream of container resource usage statistics.
  * **Logs:** Fetch the logs of the container.
  * **Console:** Access to the shell of the container.
  * **Inspect:** Fetch low-level information on Docker objects of the container.

* **Container image:** One can create an image from this container, this allows one to backup important data or save helpful configurations. You'll be able to spin up another container based on this image afterward. 
 
* **Container details:**
  * **Image:** Name of the image used to run the container.
  * **Port Configuration:** Which container ports are exposed and being mapped to hosts ports.  
  * **CMD:** The command to be executed when running the image.
  * **ENV:**  Environment variables of the container.
  * **Restart policies:** restart policies used for the container
 
* **Connected networks:**
    This section of Container details the list out the networks to which container is connected. One can leave specific network using **Leave network** button.

**Join a network** section allows one to connect the container to different networks. 
