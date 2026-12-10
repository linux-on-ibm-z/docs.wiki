# Building Cruise Control
The instructions provided below specify the steps to build [Cruise Control](https://github.com/cruise-control-for-kafka/cruise-control) 3.1.0 on Linux on IBM Z for following distributions:

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
* SLES (15 SP7, 16)
* Ubuntu (22.04, 24.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Build and Install Cruise Control

#### 1. Build using script

If you want to build Cruise Control using manual steps, go to STEP 2.

Use the following commands to build Cruise Control using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/CruiseControl). Please make sure you have `wget` installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/CruiseControl/3.1.0/build_cruise_control.sh

# Build Cruise Control
bash build_cruise_control.sh [Provide -j (Temurin17|Semeru17|OpenJDK17) option for building with specific java, Provide -t option for executing build with tests ]
```

If the build completes successfully, go to STEP 6 for test execution. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

#### 2. Install Dependencies

```shell
export SOURCE_ROOT=/<source_root>/
```

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
  ```shell
  sudo yum install -y wget tar git curl gzip procps-ng
  ```
  _**Note:**_ _Add the `--allowerasing` option to the `yum` command above if any dependency conflicts are encountered._

* SLES (15 SP7, 16)
  ```shell
  sudo zypper install -y wget tar git-core curl gzip gawk
  ```

* Ubuntu (22.04, 24.04)
  ```shell
  sudo apt-get update
  sudo apt-get install -y wget tar git curl gzip
  ```

_**Note:**_ _If you are building Apache Kafka from source, it is recommended to choose the same JDK variant for building Cruise Control._

#### 3. Install Java

* With IBM Semeru Runtime
    * Download and install IBM Semeru Runtime (Java 17) on all above mentioned distribution from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

* With Eclipse Adoptium Temurin Runtime
  * Download and install Eclipse Adoptium Temurin Runtime (Java 17) from [here](https://adoptium.net/temurin/releases?version=17&os=any&arch=any).

* With OpenJDK 17
  * RHEL (8.10, 9.6, 9.8)
    ```bash
    sudo yum install -y java-17-openjdk java-17-openjdk-devel
    ```
  * SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y java-17-openjdk java-17-openjdk-devel
    ```
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-17-jdk
    ```

_**Note:**_ _At the time of creation of these build instructions, Cruise Control was verified with Semeru and Temurin runtime version 17.0.21._

#### 4. Set environment variables
```bash
export JAVA_HOME=<path to java>
export PATH=$JAVA_HOME/bin:$PATH
```

#### 5. Download and build Cruise Control
```bash
cd $SOURCE_ROOT
git clone -b 3.1.0 https://github.com/cruise-control-for-kafka/cruise-control.git
cd cruise-control
./gradlew jar
```

#### 6. Testing (Optional)
Building kafka image needed to run tests
* Docker packages for RHEL, SLES and Ubuntu can be installed by following the instructions [here](https://docs.docker.com/engine/install/#server).

```bash
cd $SOURCE_ROOT/cruise-control
wget https://raw.githubusercontent.com/linux-on-ibm-z/dockerfile-examples/6515884d2eac78d28ccd0e0487276dd4f8aa4de5/ApacheKafka/Dockerfile
docker build -t apache/kafka:4.3.1 .
./gradlew test --continue
```

#### 7. Verification

Follow official quickstart guide given [here](https://github.com/cruise-control-for-kafka/cruise-control/tree/3.1.0#quick-start) to verify the installation. The Cruise Control server requires connection to one or more Apache Kafka servers, Apache Kafka can be downloaded from [here](https://kafka.apache.org/downloads)

_**Notes:**_
* _The default capacity configuration file (`config/capacityJBOD.json`) assumes that at least two Kafka brokers should be present, so you might need to modify the Kafka server configuration accordingly. Please check the [wiki page](https://github.com/linkedin/cruise-control/wiki/Configurations) for more configuration options._

## References:
- https://github.com/cruise-control-for-kafka/cruise-control
- https://github.com/cruise-control-for-kafka/cruise-control/wiki
