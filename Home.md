###How to run Yamcs from the development environment

Prerequisites:
* install jdk at least version 7
* install maven
* install tokyocabinets (soon to be replaced by rocksdb)



1. clone the repository:
> git clone https://github.com/yamcs/yamcs.git

2. compile and install jars in your maven repository:
> mvn compile install -Dmaven.test.skip=true

3. there is a script called make-live-devel.sh that creates a directory "live" where yamcs can be run:
> sh make-live-devel.sh

4. cd live

5. bin/yamcs-server.sh

You should get something like:
>Feb 20 17:17:40.661 [1] org.yamcs.HornetQAuthManager start WARNING:LDAP disabled, all connections are allowed and have full permissions.

>yamcsstartup success

You can now run also yamcs-monitor

>bin/yamcs-monitor.sh

and connect to yamcs at localhost:5445, using File -> Connect to Yamcs

The steps above have configured a yamcs with a "testint" instance and refmdb database. This configuration is not very useful to demonstrate anything of yamcs. We are currently working to establish a basic simulator that can be used for demonstrating basic features.
