If you have problems following the procedure below, see [[Known problems and Solutions]].

#### Prerequisites:

* JDK v8
* Maven
* yarn

#### Compile Yamcs

Build Java jars:

    mvn clean install -DskipTests

#### Build web interface

    cd yamcs-web
    yarn install
    yarn build
    cd ..

There is a script called make-live-devel.sh that creates a directory "live" where yamcs can be run:

    sh make-live-devel.sh --yss

#### Run the simulator
    cd live
    bin/simulator.sh

#### Run Yamcs
In another terminal:

1. `cd live`

2. Yamcs needs to have write access to /storage directory. If you want to use a different directory, change it in these two files:
 - etc/yamcs.yaml

3. `bin/yamcs-server.sh`

You should get something like:

    YamcsServer Server running... press ctrl-c to stop

If you built the web files you can now also visit:

    http://localhost:8090
