# Building Apache ActiveMQ

Below versions of [Apache ActiveMQ](https://activemq.apache.org/) are available in respective distributions at the time of creation of these build instructions:
*   Ubuntu 22.04 has `5.16.1`
*   Ubuntu 24.04 has `5.17.6`

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


Apache ActiveMQ binaries are available and can be downloaded from [here](http://archive.apache.org/dist/activemq). To use these binaries, different Java flavors can be installed on mentioned distributions.

_**Note:**_ _Apache ActiveMQ(v6.4.1) was verified at the time of creation of these instructions._

## 1. Install Dependencies

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
  ```shell
  sudo yum install -y wget tar net-tools procps
  ```

* SLES 15 SP7
  ```shell
  sudo zypper install -y net-tools-deprecated wget tar gzip curl awk 
  ```

* SLES 16
  ```shell
  sudo zypper install -y iproute2 wget tar gzip curl awk  
  ```

* Ubuntu (22.04, 24.04)
  ```shell
  sudo apt-get update
  sudo apt-get -y install curl wget tar net-tools
  ``` 
## 2. Install Java

* With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9).
  * Download and install IBM Semeru Runtime (Java 17 or 21 or 25) on all above mentioned distribution from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
  * Download and install Eclipse Adoptium Temurin Runtime (Java 17 or 21 or 25) from [here](https://adoptium.net/temurin/releases/).

* With OpenJDK 17
  * RHEL (8.10, 9.6,  9.8)
    ```bash
    sudo yum install -y java-17-openjdk-devel 
    ```
  * SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y --auto-agree-with-licenses java-17-openjdk java-17-openjdk-devel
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
    sudo zypper install -y --auto-agree-with-licenses java-21-openjdk java-21-openjdk-devel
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
    sudo zypper install -y --auto-agree-with-licenses java-25-openjdk java-25-openjdk-devel
    ```
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-25-jdk
    ```
    
 _**Note:**_ _Versions (v17.0.19 and v21.0.11 and v25.0.3) of IBM Semeru Runtime and (v17.0.19 and v21.0.11 and v25.0.3) of Adoptium Temurin Runtime were used at the time of creation of these instructions._

## 3. Set JAVA_HOME

*   Set JAVA_HOME and PATH

	```shell
  	export JAVA_HOME=<Path to Java>
  	export PATH=$JAVA_HOME/bin:$PATH
	```

## 4. Start ActiveMQ

To start the process, extract binary tarball to /<source_root>/ and follow steps given below
```bash
export SOURCE_ROOT=/<source_root>/
export PATH=$JAVA_HOME/bin:$PATH
cd $SOURCE_ROOT/<apache-activemq_binary_folder>/bin
./activemq console  # Run ActiveMQ as a foreground process or
./activemq start  # Run ActiveMQ as a daemon process
```

## 5. Test the Installation (Optional)

Steps to test Apache ActiveMQ installation can be found on their offical website [here](https://activemq.apache.org/components/classic/documentation/getting-started#:~:text=a%20separate%20process.-,Testing%20the%20Installation,-Using%20the%20administrative).

## References:
- http://activemq.apache.org/getting-started.html
- http://activemq.apache.org/web-samples.html
- http://activemq.apache.org/examples.html
