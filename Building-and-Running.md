## Building

- prerequisities 
    - Java 8, maven
    - on Ubuntu 17.10:
    ```
    apt-get install oracle-java8-installer maven
    ```

- download sources from git: https://github.com/tmshlvck/smart-validator.git
- or download sources in zip archive:
   https://github.com/tmshlvck/smart-validator/archive/master.zip
- using maven:
    ```
    mvn clean
    mvn clean package -DskipTests
    ```
- the resulting package is compiled and packaged in
   rpki-validator-app/target/rpki-validator-app-<version>-SNAPSHOT-dist.tar.gz

## Running

- the package (either downloaded pre-built or compiled) contains the full
   application and necessary libraries to run the validator
- steps to run the package are:
    ```
    tar zxf rpki-validator-app-2.24-SNAPSHOT-dist.tar.gz 
    cd rpki-validator-app-2.24-SNAPSHOT/
    ./rpki-validator.sh start
    ```
- after that the validator web interface shoud be accessible on
   http://localhost:8080