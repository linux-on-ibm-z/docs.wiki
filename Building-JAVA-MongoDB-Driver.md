# Building MongoDB Java Driver

Below versions of [MongoDB Java Driver](https://mongodb.github.io/mongo-java-driver/) are available in respective distributions at the time of creation of these build instructions:

* Ubuntu (22.04, 24.04) have `3.6.3`

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


MongoDB Java Driver Jars are available and can be downloaded from [here](https://repo1.maven.org/maven2/org/mongodb/mongodb-driver-sync/). Refer to instructions [here](https://docs.mongodb.com/drivers/java/sync/current/) for installation and usage of this driver. To use these Jars, Java needs to be installed on mentioned distributions.

_**Note:** MongoDB Java Driver version 5.17.0 was verified at the time of creation of these instructions._

### 1.  Install Dependencies

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
  ```shell
  sudo yum install -y tar wget curl
  ```
  _**Note:**_ _Add the `--allowerasing` option to the `yum` command above if any dependency conflicts are encountered._

* SLES  (15 SP7, 16)
  ```shell
  sudo zypper install -y wget tar curl gawk which
  ```
  
* Ubuntu (22.04, 24.04)
  ```shell
  sudo apt-get update
  sudo apt-get install -y tar wget curl
  ```
  
* Build libffi library (For AdoptOpenJDK8 hotspot on Ubuntu 24.04)
  ```shell
  cd $SOURCE_ROOT/
  sudo apt-get install -y build-essential
  wget ftp://sourceware.org/pub/libffi/libffi-3.2.1.tar.gz
  tar xvfz libffi-3.2.1.tar.gz
  cd libffi-3.2.1
  ./configure --prefix=/usr/local
  make
  sudo make install
  sudo ldconfig
  sudo ldconfig /usr/local/lib64
  ```

  
### 2. Install Java

* With IBM Semeru Runtime
  * Download and install IBM Semeru Runtime (Java 8, Java 11, Java 17 or Java 21) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

* With Eclipse Adoptium Temurin Runtime
  * Download and install Eclipse Adoptium Temurin Runtime (Java 11, Java 17 or Java 21) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
    
* Download and install AdoptOpenJDK Hotspot (Java 8) from [here](https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/download/jdk8u282-b08/OpenJDK8U-jdk_s390x_linux_hotspot_8u282b08.tar.gz) only for Ubuntu 24.04.

* With OpenJDK 8
  * RHEL (8.10, 9.6, 9.8)
    ```bash
    sudo yum install -y java-1.8.0-openjdk java-1.8.0-openjdk-devel
    ```
  * SLES 15 SP7
    ```bash
    sudo zypper install -y java-1_8_0-openjdk-devel 
    ```
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-8-jdk
    ```

* With OpenJDK 11
  * RHEL (8.10, 9.6, 9.8)
    ```bash
    sudo yum install -y java-11-openjdk
    ```
  * SLES 15 SP7
    ```bash
    sudo zypper install -y java-11-openjdk-devel
    ```
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-11-jdk
    ```

* With OpenJDK 17
  * RHEL (8.10, 9.6, 9.8)
    ```bash
    sudo yum install -y java-17-openjdk 
    ```
  * SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y java-17-openjdk-devel
    ```
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-17-jdk
    ```

* With OpenJDK 21
  * RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
    ```bash
    sudo yum install -y java-21-openjdk
    ```
  * SLES (15 SP7, 16) 
    ```bash
    sudo zypper install -y java-21-openjdk-devel 
    ```
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-21-jdk
    ```
_**Note:** Versions (v8.0.422.0, v11.0.21, v17.0.15 and v21.0.1.0) of IBM Semeru Runtime and (1.8.0_8u282b08, v11.0.21, v17.0.9, 21.0.2) of Adoptium Temurin Runtime were used at the time of creation of these instructions._

### 3. Set environment variables
```bash
export JAVA_HOME=<path to Java installation directory>
export PATH=$JAVA_HOME/bin:$PATH
```

### 4. Basic validation test (Optional)
To validate the installation, refer [here](https://docs.mongodb.com/manual/installation/).

## References:

- [MongoDB Java Driver Documentation](https://docs.mongodb.com/ecosystem/drivers/java/)
- [MongoDB Java Driver GitHub](https://github.com/mongodb/mongo-java-driver)
- [MongoDB Java Driver Compatibility](https://docs.mongodb.com/drivers/java/sync/current/compatibility/)
- [MongoDB Java Driver Quick Start](https://www.mongodb.com/docs/drivers/java/sync/current/quick-start/)
