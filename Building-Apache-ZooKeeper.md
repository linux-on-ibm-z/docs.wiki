# Building Apache ZooKeeper 

Below versions of Apache ZooKeeper are available in respective distributions at the time of creation of these instructions:

* Ubuntu (22.04) has `3.4.13`
* Ubuntu (24.04) has `3.9.1`

## _General Notes:_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._  

Apache ZooKeeper binaries are available and can be downloaded from [here](https://zookeeper.apache.org/releases.html). To use these binaries, different Java flavors can be installed on mentioned distributions.

_**Note:** Apache ZooKeeper(v3.9.6) was verified at the time of creation of these instructions_

## 1. Install Java
* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/temurin/releases/).

* With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    * Download and install IBM Semeru Runtimes (Java 8, 11, 17 or 21) on all above mentioned distribution from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads/)

* With OpenJDK 8

    * RHEL (8.10, 9.6, 9.7, 9.8)

      ```bash
      sudo yum install -y java-1.8.0-openjdk
      ```

    * SLES (15 SP7)

      ```bash
      sudo zypper install -y java-1_8_0-openjdk
      ```

    * Ubuntu (22.04, 24.04)

      ```bash
      sudo apt-get update
      sudo apt-get install -y openjdk-8-jdk
      ```

* With OpenJDK 11

    * RHEL (8.10, 9.6, 9.7, 9.8)

      ```bash
      sudo yum install -y java-11-openjdk
      ```

    * SLES (15 SP7)

      ```bash
      sudo zypper install -y java-11-openjdk-devel
      ```

    * Ubuntu (22.04, 24.04)

      ```bash
      sudo apt-get update
      sudo apt-get install -y openjdk-11-jdk
      ```

* With OpenJDK 17

    * RHEL (8.10, 9.6, 9.7, 9.8)

      ```bash
      sudo yum install -y java-17-openjdk
      ```

    * SLES (15 SP7, 16)

      ```bash
      sudo zypper install -y java-17-openjdk-devel
      ```

    * Ubuntu (22.04, 24.04)

      ```bash
      sudo apt-get update
      sudo apt-get install -y openjdk-17-jdk
      ```

* With OpenJDK 21

    * RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)

      ```bash
      sudo yum install -y java-21-openjdk
      ```

    * SLES (15 SP7, 16)

      ```bash
      sudo zypper install -y java-21-openjdk-devel
      ```

    * Ubuntu (22.04, 24.04)

      ```bash
      sudo apt-get update
      sudo apt-get install -y openjdk-21-jdk
      ```

## 2. Set Environment Variables

```bash
export JAVA_HOME=<Path to Java>
export PATH=$JAVA_HOME/bin:$PATH
```

## 3. Start server (Optional)

To start the server, extract binary tar to `/<source_root>/` and follow steps given below.

```bash
cd /<source_root>/<apache_zookeeper_binary_folder>/
mv conf/zoo_sample.cfg conf/zoo.cfg

bin/zkServer.sh start
bin/zkCli.sh
```
_**Note:**_ 
* _If encountering error message 'Starting zookeeper ... FAILED TO START', please check whether 'ps' command is enabled in bash._
* _User can rename existing sample config file or create their own zoo.cfg._

### References:

- <https://zookeeper.apache.org/>
