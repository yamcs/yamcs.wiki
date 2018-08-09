#### Prerequisites:

* JDK v8
* Maven
* yarn

#### Build

Build Java jars:

    mvn clean install -DskipTests

Build web interface

    cd yamcs-web
    yarn install
    yarn build
    cd ..

#### Run sample configuration
The root folder contains a script `make-live-devel.sh`. This script creates a directory `live` that mimics the structure of a package installation but where jars and web files are symlinks to the previously built code:

    ./make-live-devel.sh --yss

#### Run the sample simulator
    cd live
    bin/simulator.sh

#### Run Yamcs
In another terminal:

1. `cd live`

2. Yamcs needs to have write access to /storage directory. If you want to use a different directory, change it in `etc/yamcs.yaml`

3. `bin/yamcs-server.sh`

You should get something like:

    YamcsServer Server running... press ctrl-c to stop

If you built the web files you can now also visit:

    http://localhost:8090
