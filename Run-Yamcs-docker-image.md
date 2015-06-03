## Purpose
Docker is a platform that allows to deploy and run applications. It gets the Yamcs server deployed and tested quickly in a controlled environment without the need of running a virtual machine.

The Yamcs Docker images have been tested currently on Linux only.

## Prerequisites: Install Docker
Follow the instructions available on the Docker website for your platform: 
https://docs.docker.com/installation/

Try running the docker image "hello-world" as explained on the Docker website. If this works, you are good to continue.


## Building the Yamcs Docker images

### Available images:
Currently, two images are available:
* *java* is an intermediate image based on Ubuntu 14.04 and Oracle Java 8.
* *yamcs-vanilla* is the actual Yamcs image

### *yamcs-vanilla* description:
When building the image, Docker gets, builds and installs the latest Yamcs from the git repository and configures it with the default configuration file to run against the simulator.

When you run the image:

1. Yamcs server is started.
2. The simulator is started.
3. Both of them communicates and you can start playing with Yamcs (connect with yamcs-monitor, yamcs-studio, ...)


## Build the Docker images
Execute the following sequence of commands:
> git clone https://github.com/m-sc/yamcs-docker.git yamcs-docker

> cd yamcs-docker

> cd java 

> ./build

> cd ../yamcs-vanilla

> ./build

## Running the Yamcs Server as a Docker container
The image *yamcs-vanilla* contains the Yamcs server executing against the default simulator. Both are started when the container starts.

This commands starts a Docker container running the *yamcs-vanilla* image:

> ./run myYamcsServer 5445 8090

This starts a *yamcs-vanilla* container, specifying the container name and the local TCP ports to access HornetQ and WebServices.

To start a second *yamcs-vanilla* container, execute the run script with different parameters for the container name, and the TCP ports.

## Tips and Tricks with docker

* To list the existing containers:
> docker ps -a

* To access the console of an existing container:
> docker exec -it \<container_id\> bash

* To stop an existing container:
> docker stop \<container_id\>

* To re-start a stopped container:
> docker start \<container_id\>

* To remove a container (note this does remove the image):
> docker rm \<container_id\>
