# Building Apache Kafka

### **_General Notes:_**

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Starting with version 3.2.0, Apache Kafka binaries include native support for s390x and can be downloaded from [here](https://kafka.apache.org/downloads).  To use these binaries, different Java flavors can be installed on mentioned distributions.

_**Note**: Apache Kafka (v4.4.0) was verified at the time of creation of these instructions_

## 1. Install Dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

### 1.1.  Install Basic Dependencies

  * RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
      ```shell
      sudo yum install -y tar gzip wget
      ```
  * SLES (15 SP7, 16)
      ```shell
      sudo zypper install -y tar gzip wget
      ```
  * Ubuntu (22.04, 24.04)
      ```shell
      sudo apt-get update
      sudo apt-get -y install tar gzip wget
      ```

### 1.2. Install Java

* With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9).
  * Download and install IBM Semeru Runtime (Java 17, 21 and 25) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
  * Download and install Eclipse Adoptium Temurin Runtime (Java 17, 21 and 25) from [here](https://adoptium.net/temurin/releases/).

* With OpenJDK 17
  * RHEL (8.10, 9.6, 9.8)
    ```bash
    sudo yum install -y java-17-openjdk-devel
    ```
  * SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y java-17-openjdk java-17-openjdk-devel
    ```
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-17-jdk
    ```

* With OpenJDK 21
  * RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
    ```bash
    sudo yum install -y java-21-openjdk-devel
    ```
  * SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y java-21-openjdk java-21-openjdk-devel
    ```    
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-21-jdk
    ```
    
* With OpenJDK 25
  * RHEL (9.6, 9.8, 10.0, 10.2)
    ```bash
    sudo yum install -y java-25-openjdk-devel
    ```
  * SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y java-25-openjdk java-25-openjdk-devel
    ```    
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-25-jdk
    ```    

 _**Note:** Versions v17.0.18, v21.0.9, v25.0.2 of IBM Semeru Runtime and v17.0.18, v21.0.9, v25.0.2 of Adoptium Temurin Runtime were used at the time of creation of these instructions._

### 1.3. Set Environment Variables

```bash
export JAVA_HOME=<path to jdk dir>
export PATH=$JAVA_HOME/bin:$PATH
```

## 2. Install Apache Kafka

Extract the Apache Kafka binary tarball to $SOURCE_ROOT.

## 3. Verification (Optional)

Follow official [quickstart guide](https://kafka.apache.org/quickstart) to verify the installation.

## References:
- https://kafka.apache.org/
- https://kafka.apache.org/quickstart
