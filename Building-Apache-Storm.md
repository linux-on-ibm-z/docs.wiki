# Apache Storm

#### _General Notes:_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Apache Storm binaries are available and can be downloaded from [here](https://storm.apache.org/downloads.html).

_**Note:** Apache Storm version 3.1.0 was verified at the time of creation of these instructions_

## 1. Install dependencies
```
export SOURCE_ROOT=/<source_root>/
```
* RHEL 8.10
  ```bash
  sudo yum install -y hostname curl which procps tar wget python3 diffutils
  sudo ln /usr/bin/python3 /usr/bin/python
  ```

* RHEL (9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
  ```bash
  sudo yum install -y curl which procps tar wget python3
  ```

* SLES (15 SP7, 16.0)
  ```bash
  sudo zypper install -y curl which tar wget python311 procps
  sudo ln -sf /usr/bin/python3.11 /usr/bin/python3
  ```

* Ubuntu (22.04, 24.04)
  ```bash
  sudo apt update
  sudo apt-get install -y curl tar wget python3 gnupg2
  ```

## 2. Install Java

* RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)

   * With Eclipse Temurin
      * Download and install Eclipse Temurin JDK (Java 25) from [here](https://adoptium.net/temurin/releases/).
   
   * With IBM Semeru Runtime
      * Download and install IBM Semeru Runtime (Java 25) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads/).

   * With OpenJDK25
      ```bash
      sudo yum install -y java-25-openjdk-devel
      ```

* SLES (15 SP7, 16.0)

   * With Eclipse Temurin
      * Download and install Eclipse Temurin JDK (Java 25) from [here](https://adoptium.net/temurin/releases/).

   * With IBM Semeru Runtime
      * Download and install IBM Semeru Runtime (Java 25) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads/).

   * With OpenJDK25
      ```bash
      sudo zypper install -y java-25-openjdk-devel
      ```
* Ubuntu (22.04, 24.04)

   * With Eclipse Temurin 
      * Download and install Eclipse Temurin JDK (Java 25) from  [here](https://adoptium.net/temurin/releases/).

   * With IBM Semeru Runtime 
      * Download and install IBM Semeru Runtime (Java 25)  from  [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads/).

   * With OpenJDK25
      ```bash
      sudo apt-get update
      sudo apt-get install -y openjdk-25-jdk
      ```  

## 3. Set environment variables
```bash
export JAVA_HOME=<path to java>
export PATH=$JAVA_HOME/bin:$PATH
```

Note: Please refer to [Storm docs](https://storm.apache.org/releases/current/Tutorial.html) for starting the server.
	
## References:
- http://storm.apache.org/releases/current/index.html
- https://github.com/apache/storm/blob/v3.1.0/DEVELOPER.md
