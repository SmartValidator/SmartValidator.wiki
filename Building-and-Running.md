## Building

- Prerequisite
    - Java 8, Maven
    - on Ubuntu 17.10:
    ```
    apt-get install oracle-java8-installer maven
    ```

- Download sources from git: https://github.com/tmshlvck/smart-validator.git
- or download sources in zip archive:
   https://github.com/tmshlvck/smart-validator/archive/master.zip
- Build the package using maven:
    ```
    mvn clean
    mvn package -DskipTests
    ```
- The resulting package is compiled and packaged in
   rpki-validator-app/target/rpki-validator-app-<version>-SNAPSHOT-dist.tar.gz

## Downloading the pre-compiled package

You can download pre-compiled package created for each release. Go to releases, and pick the latest one.

## Running

- Prerequisite:
    - Java 8
    - on Ubuntu 17.10:
    ```
    apt-get install oracle-java8-installer
    ```
- The package (either downloaded pre-compiled package or own build result) contains the full
   application and necessary libraries to run the validator
- Steps to run the package are:
    ```
    tar zxf rpki-validator-app-2.24-SNAPSHOT-dist.tar.gz 
    cd rpki-validator-app-2.24-SNAPSHOT/
    ./rpki-validator.sh start
    ```
- After that the validator web interface shoud be accessible on
   http://localhost:8080