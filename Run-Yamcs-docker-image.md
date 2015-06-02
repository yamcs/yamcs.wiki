### Purpose
Docker is a platform that allows to deploy and run applications. It gets the Yamcs server tested and deployed as fast as possible.

The Yamcs Docker images have been tested currently on Linux only.

### Prerequisites: Install Docker
Follow the instructions available on the Docker website: 
https://docs.docker.com/installation/

Try running the docker image "hello-world" as explained on the Docker website. If this works, you are good to continue.


### Building the Yamcs Docker images
Execute the following sequence of commands:
> git clone https://github.com/m-sc/yamcs-docker.git yamcs-docker

> cd yamcs-docker

> cd java 

> ./build

> cd ../yamcs-vanilla

> ./build

### Running the Yamcs Server as a Docker container
The image yamcs-vanilla contains the Yamcs server executing against the default simulator. Both are started when the container starts.
> ./run myYamcsServer 5445 8090

### Tips and Tricks with docker
