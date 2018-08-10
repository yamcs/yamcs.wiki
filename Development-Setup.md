### Prerequisites:

* JDK v8
* Maven
* yarn

### Build

Build Java jars:

    mvn clean install -DskipTests

Build web interface

    cd yamcs-web
    yarn install
    yarn build
    cd ..

### Prepare sample configuration
The root folder contains a script `make-live-devel.sh`. This script creates a directory `live` that mimics the structure of a package installation but where jars and web files are symlinks to the previously built code:

    ./make-live-devel.sh --yss

By default this configuration will store data to `/storage/yamcs-data`. Ensure this folder exists and that you can write to it. You can choose a different location by changing the location in `live/etc/yamcs.yaml`.

### Run the sample simulator
    cd live
    bin/simulator.sh

### Run Yamcs
In another terminal:

    cd live
    bin/yamcs-server.sh

When you see `Server running... press ctrl-c to stop` your server is fully started. If you built the web files you can now also visit the built-in web interface by navigating to `http://localhost:8090`.