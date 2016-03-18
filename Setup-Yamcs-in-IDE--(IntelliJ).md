# Introduction
Although not mandatory it is recommended to use an IDE to contribute to the Yamcs code.
Possible IDE includes IntelliJ, Eclipse or NetBeans.
This section focus on IntelliJ and describes the steps to:
 * Load and Browse Yamcs project in IntelliJ
 * Create Build configuration
 * Create Run/Debug configuration


# Prerequisites

Get Yamcs source code from Git.

    git clone https://github.com/yamcs/yamcs.git

Compile it using Maven.

    mvn clean install -DskipTests

Create the live directory.

    ./make-live-devel.sh

Check Yamcs is running fine:

    cd live
    bin/yamcs-server.sh

You can see this line: 

    "Server running... press ctrl-c to stop"

# Load and Browse Yamcs project in IntelliJ


Get the Community (free) version of IntelliJ:
https://www.jetbrains.com/idea/

Start IntelliJ, from its installation directory type:

    bin/idea.sh

![](https://cloud.githubusercontent.com/assets/7781399/13851193/7dbd8dec-ec5d-11e5-87fb-d752cb3ca820.png)

Import Project -> Select Yamcs directory -> Import Project from external model 

-> Select Maven
               
-> Next -> Select Import Maven projects automatically
              
-> Next
              
-> Next
             
-> Next -> Please select project SDK -> Add -> JDK -> Select Home Directory for JAVA 8 JDK -> Select it on the left column
               
-> Next
               
-> Finish

IntelliJ will now download dependencies and index the project.


# Create Build configuration

The next step is to create a Build configuration to run the maven build.

This will allow to trigger the build from the IDE and link errors to the source code in case of Java compilation errors.

Open Window "Maven Projects", select Yamcs -> Lifecycle -> install, right click and select "Create yamcs'[..."

![](https://cloud.githubusercontent.com/assets/7781399/13851194/7dbf168a-ec5d-11e5-811e-0f70540a7aca.png)

Edit the command line to: "_clean install -DskipTests_"

Select OK

On the upper right corner, select your new run config and run it.

Check that the Maven Build is successful.


# Create Run configuration


This is to run and debug Yamcs from the IDE.

### Create the configuration
From menu Run->Edit configuration..., Add New Configuration (the green Plus button) -> Application

Name: YamcsServer

Main class: org.yamcs.YamcsServer

Use classpath of module: yamcs-core

Working directory: set it to the "[...]/yamcs/live" directory

JRE: your Java 8

Before Launch: add new "External tool" with the following parameters: 

Program: cp

Parameters: -rL $ProjectFileDir$/live/etc/.  $ProjectFileDir$/yamcs-core/target/classes/

(This is to copy the configuration file where the process will look for it... might be improved)

![](https://cloud.githubusercontent.com/assets/7781399/13851399/47d0f358-ec5e-11e5-9630-d926662681db.png)

### Set the path to load other yamcs libraries

Menu File->Project Structure...-

Select Libraries, add (green plus button) -> java -> select your 'yamcs/live/lib' directory -> OK

In "Choose Modules" window, select yamcs-core.

### Test the run configuration

Select the configuration and run it.

Check that the Server has started properly.

You can see this line: 

    "Server running... press ctrl-c to stop"

# Test the debug mode

Put a breakpoint in YamcsServer.main()

Start the run configuration in debug mode.

IntelliJ should break on the line.

![](https://cloud.githubusercontent.com/assets/7781399/13851480/b1d58264-ec5e-11e5-9337-9049b4ddc93d.png)
