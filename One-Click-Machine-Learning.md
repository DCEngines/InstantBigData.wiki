Once click machine learning package consists of 1 container running on a host(Servicehost).User can manage the container(s) on CMUI.

Nginx service is running on the ibd_nginx container for a container name,container ip resolution,this container is usefull to get the access of WEB UIs running inside the container from the user's browser.All Containers are part of an Overlay network called ibd.

Servicehost is part of docker swarm cluster

## One-Click Machine Learning
The One-Click Machine Learning app template supports all the popular machine learning frameworks allowing you to define models and then train them. 
* Build on Ubuntu:16.04, this app template comes pre-configured with:
  * Python Virtualenv
  * R Programming Language
  * NumPy
  * Pandas
  * Matplotlib
  * Nose
  * SymPy
  * Scikit-learn
  * TensorFlow
  * Keras
  * PyTorch with python 3.5/2.7 CUDA 8
  * Torchvision
  * SpaCy
  * Gensim
  * R Shiny
  * Jupyter Notebook
  * Theano
  * H5py

* Configuration: 
  * Name: Name of the container.
  * Port mapping:  User can specify a specific host port mapping for a specific container port, else the container port will be mapped to a random host port.
  * Network: Name of the network.

* How to open Jupyter notebook:
  * Go inside the container & run the below command: 
   ```sh 
   jupyter notebook list 
   ```
  * Copy the token given as output & open browser and type,   
   ```sh
   http://<host address>:<mapped port for 8888>/token=<token taken from above step>
   ````
* How to SSH: 
  ```sh
  sh> ssh root@<host_ip> -p <mapped_port>
  ```
  * host_ip:  It is the host IP where One-Click Machine Learning container is created.
  * mapped_port: It is the host port that is mapped to One-Click Machine Learning container’s 22 port.

* SSH Credentials:
  * UserName: root
  * Password: root@123
