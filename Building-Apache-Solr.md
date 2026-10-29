# Building Apache Solr

### **_General Notes:_**
* _When following the steps below, please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Apache Solr binaries are available and can be downloaded from [here](https://solr.apache.org/downloads.html). To use these binaries, different Java flavors can be installed on mentioned distributions.

_**Note:** Apache Solr (v10.1.0) was verified at the time of creation of these instructions_

### 1. Install Dependencies
```bash
export SOURCE_ROOT=/<source_root>/
```
*   RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
    ```shell
	sudo yum install -y git tar wget lsof procps-ng
    ```

*   SLES (15 SP7, 16)
    ```shell
	sudo zypper install -y git tar wget gzip gawk lsof procps
    ```

*   Ubuntu (22.04, 24.04)
    ```shell
	sudo apt-get update
	sudo apt-get install -y git tar wget lsof
    ```

### 2. Install Java

* With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9).
  * Download and install IBM Semeru Runtime (Java 21, Java 25) on all above mentioned distribution (except Ubuntu 25.X) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
  * Download and install Eclipse Adoptium Temurin Runtime (Java 21, Java 25) from [here](https://adoptium.net/temurin/releases/).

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
  * SLES 16
    ```bash
    sudo zypper install -y --auto-agree-with-licenses java-25-openjdk java-25-openjdk-devel
    ```
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-25-jdk
    ```

 _**Note:**_
 - _SLES does not provide OpenJDK 25 in its official repositories. Use an alternative distribution (e.g., Eclipse Temurin or IBM Semeru) if you need to build on SLES._
 - _At the time of creation of these build instructions, Apache Solr 10.1.0 was verified with Eclipse Adoptium Temurin Runtime version 21.0.10 (build 21.0.10+7), Eclipse Adoptium Temurin Runtime version 25.0.2 (build 25.0.2+10), IBM Semeru Runtime version 21.0.10 (build 21.0.10+7.1) and IBM Semeru Runtime version 25.0.2 (build 25.0.2+10.1)._


### 3. Set Environment Variables

*   Set JAVA_HOME and PATH

	```shell
  	export JAVA_HOME=<Path to Java>
  	export PATH=$JAVA_HOME/bin:$PATH
	```

### 4. Verification

#### 4.1. Start Solr and create a core
Extract Apache Solr binary tar to `$SOURCE_ROOT` and follow steps given below.

```shell
cd $SOURCE_ROOT/<Apache_Solr_binary_folder>/bin
sudo chmod a+x solr
./solr start --user-managed
./solr create -c sample
```
#### 4.2. Expected Output

The`./solr start` command will start the Solr server on port 8983. The `./solr create -c sample` command should create a core and output:
```
Created new core 'sample'
```
Access the Solr Admin Console at: `http://HOST_IP:8983/solr/`

### References:

- https://solr.apache.org/
