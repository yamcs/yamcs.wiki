If you have problems following the procedure below, see [[Known problems and Solutions]].
(example commands are valid for Ubuntu)

#### Prerequisites:
1. Install git:

    ```
    sudo apt-get install git
    ```

2. Install JDK version 8:

 * Either download from oracle, or
 * `apt-get install openjdk-o` (from Ubuntu 14.10), or
 * follow these instructions: http://askubuntu.com/questions/521145/how-to-install-oracle-java-on-ubuntu-14-04

3. Install maven:

    ```
    sudo apt-get install maven
    ```


#### Download and compile Yamcs
Clone the repository:
    git clone https://github.com/yamcs/yamcs.git

Compile and install jars in your maven repository:
    cd yamcs
    mvn compile install -Dmaven.test.skip=true

There is a script called make-live-devel.sh that creates a directory "live" where yamcs can be run:

    sh make-live-devel.sh

#### Run the simulator
    cd live
    bin/simulator.sh

#### Run Yamcs
In another terminal:

1. `cd live`

2. Yamcs needs to have write access to /storage directory. It uses that for ActiveMQ/Artemis paging and also for archive. If you want to use a different directory, please change it in these two files:
 - etc/artemis.xml 
 - etc/yamcs.yaml

3. `bin/yamcs-server.sh`

You should get something like:

    Feb 20 17:17:40.661 [1] org.yamcs.HornetQAuthManager start WARNING:LDAP disabled, all connections are allowed and have full permissions.
    org.yamcs.YamcsServer setupYamcsServer INFO:Server running... press ctrl-c to stop

You can now run also yamcs-monitor

    bin/yamcs-monitor.sh

and connect to yamcs on localhost port 8090, using File -> Connect to Yamcs

#### Setup the IDE
You can continue by importing Yamcs in the IntelliJ IDE following instructions on this page:
[Setup-Yamcs-in-IDE](https://github.com/yamcs/yamcs/wiki/Setup-Yamcs-in-IDE--(IntelliJ))

#### Run Yamcs-Studio

Prerequisite: Java 8

Assuming you have downloaded and unzipped the yamcs studio from 
https://github.com/yamcs/yamcs-studio/releases

1. Run yamcs-studio

    ./Yamcs\ Studio

2. Select as workspace a new non-existing directory 

3. Delete the default created project CSS

4. Select File->Import, then General -> Existing Projects into Workspace and then select the directory from git yamcs-simulation/yamcs-studio-workspace

5. Select the two projects BOY Examples and Simulator for import.

6. Edit preferences -> Yamcs Server
select hostname = the hostname or IP of the server running the yamcs server if different than localhost. 

7. Double click Simulator-> TMPara -> FlightData.opi
The displays should be open and show data.