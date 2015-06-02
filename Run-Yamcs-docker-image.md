#### Purpose
Docker is a platform that allows to deploy and run applications. It gets the Yamcs application tested and deployed as fast as possible.

#### Prerequisites: Install Docker
Follow the instruction available on the Docker website: 
https://docs.docker.com/installation/

Try running the docker image "HelloWorld" as explained on the Docker website. If this works, you are good to continue.


#### Building the Yamcs Docker images
> git clone https://github.com/m-sc/yamcs-docker.git
> cd java 
> ./build
> cd ../yamcs-vanilla
> ./build

#### Running the Yamcs Server as a Docker container
> ./run myYamcsServer 5445 8090

### Tips and Tricks with docker
