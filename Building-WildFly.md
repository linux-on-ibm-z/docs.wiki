# Building WildFly

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

[WildFly](https://www.wildfly.org/) binaries are available and can be downloaded from [here](https://wildfly.org/downloads/). To use these binaries, different Java flavors can be installed on mentioned distributions.

_**Note:**_ WildFly version 42.0.0.Final was verified at the time of creation of these instructions
## 1. Install Java

```bash
export SOURCE_ROOT=/<source_root>/
```

* With IBM Semeru Runtime
  * Download and install IBM Semeru Runtime (Java 17, 21 or 25) on all above mentioned distribution from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

* With Eclipse Adoptium Temurin Runtime
  * Download and install Eclipse Adoptium Temurin Runtime (Java 17, 21 or 25) from [here](https://adoptium.net/temurin/releases/).

* With OpenJDK 17
  * RHEL (8.10, 9.6, 9.8)
    ```bash
    sudo yum install -y java-17-openjdk  
    ```
  * SLES (15 SP7, 16) 
    ```bash
    sudo zypper install -y java-17-openjdk
    ```
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-17-jre
    ```

* With OpenJDK 21
  * RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
    ```bash
    sudo yum install -y java-21-openjdk
    ```
  * SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y java-21-openjdk
    ```
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-21-jre
    ```

* With OpenJDK 25
  * RHEL (9.6, 9.8, 10.0, 10.2)
    ```bash
    sudo yum install -y java-25-openjdk
    ```
  * SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y java-25-openjdk
    ```
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-25-jdk
    ```
_**Note:** Versions (v17.0.17+10, v21.0.9+10 and v25.0.1+8) of IBM Semeru Runtime and (v17.0.17+10,v21.0.9+10 and v25.0.1+8) of Adoptium Temurin Runtime were used at the time of creation of these instructions_

## 2. Set environment variables
```bash
export JAVA_HOME=<path to Java installation directory>
export PATH=$JAVA_HOME/bin:$PATH
```

## 3. Run the server

To start the server, extract binary tar to /<source_root>/ and follow steps given below

* Standalone Mode

```bash
sh $SOURCE_ROOT/<wildfly-<version>_binary_folder>/bin/standalone.sh -b 0.0.0.0 -bmanagement 0.0.0.0
```

* Domain Mode

```bash
sh $SOURCE_ROOT/<wildfly-<version>_binary_folder>/bin/domain.sh -b 0.0.0.0 -bmanagement 0.0.0.0
```

_**Note:**_ If the server fails to start on with the error `WFLYCTL0113: '' is an invalid value for parameter instance-id. Values must have a minimum length of 1 characters`, make sure the `hostname` command is installed and the environment variable is set via ```export HOSTNAME=`hostname` ```

Open `http://<ip_address>:8080/` in your browser to access Web UI.
## References:
- <https://wildfly.org>
- <https://github.com/wildfly/wildfly>
