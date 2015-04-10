If you have problems following the procedure below, see [[Known problems and Solutions]].

#### Prerequisites:
* install git; on Ubuntu:

> sudo apt-get install git

* install jdk at least version 7; on Ubuntu:

> sudo apt-get install openjdk-7-jdk

* install maven; on Ubuntu:

> sudo apt-get install maven

* install tokyocabinets (soon to be replaced by rocksdb); On Ubuntu:

> sudo apt-get install libtokyocabinet-dev

* install java bindings for tokyocabinet; on Ubuntu:

> wget http://fallabs.com/tokyocabinet/javapkg/tokyocabinet-java-1.24.tar.gz

> tar xzvf tokyocabinet-java-1.24.tar.gz

> cd tokyocabinet-java-1.24

> export JAVA_HOME=/usr/lib/jvm/java-7-openjdk-amd64

> ./configure

> make

> sudo make install

#### Download and compile Yamcs
1. clone the repository:
> git clone https://github.com/yamcs/yamcs.git

2. compile and install jars in your maven repository:
> mvn compile install -Dmaven.test.skip=true

3. there is a script called make-live-devel.sh that creates a directory "live" where yamcs can be run:
> sh make-live-devel.sh
#### Run the simulator
1. cd live

2. bin/simulator.sh

#### Run Yamcs
In another terminal:
1. cd live

2. Yamcs needs to have write access to /storage directory. It uses that for hornetq paging and also for archive. If you want to use a different directory, please change it in these two files:
 - etc/hornetq-configuration.xml 
 -  etc/yamcs.yaml

3. bin/yamcs-server.sh

You should get something like:
>Feb 20 17:17:40.661 [1] org.yamcs.HornetQAuthManager start WARNING:LDAP disabled, all connections are allowed and have full permissions.

>yamcsstartup success

You can now run also yamcs-monitor

>bin/yamcs-monitor.sh

and connect to yamcs at <hostname>:5445, using File -> Connect to Yamcs

#### Run Yamcs-Studio

Prerequisite: Java 8

Assuming you have downloaded and unzipped the yamcs studio from 
https://github.com/yamcs/yamcs-studio/releases

1. Run yamcs-studio
>./yamcs-studio

2. Select as workspace a new non-existing directory 

3. Delete the default created project CSS

4. Select File->Import, then General -> Existing Projects into Workspace and then select the directory from git yamcs-simulation/yamcs-studio-workspace

5. Select the two projects BOY Examples and Simulator for import.

6. Edit preferences
CSS Applications -> Yamcs 
select hostname = the hostname or IP of the server running the yamcs server if different than localhost. 

**After changing the connection properties, the yamcs-studio has to be restarted (bug to be fixed soon) **

6. Double click Simulator-> TMPara -> FlightData.opi
The displays should be open and show data.

