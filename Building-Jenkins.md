# Building Jenkins

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _Latest installers for Ubuntu and RHEL are available [here](https://www.jenkins.io/doc/book/installing/linux/). Also .deb and .rpm available through [release page](https://github.com/jenkinsci/jenkins/releases/tag/jenkins-2.580.3)._

_**Note:** Jenkins version 2.580.3 was verified at the time of creation of these instructions_

Download binary(.war) for Jenkins latest version from [here](https://www.jenkins.io/download/).

### 1. Install Dependencies

* RHEL 8.10
  ```shell
  sudo yum install -y tar wget curl lsof which fontconfig
  ```

* RHEL (9.6, 9.8)
  ```shell
  sudo yum install -y tar wget curl lsof which fontconfig
  ```
  _**Note:**_ _Add the `--allowerasing` option to the `yum` command above if any dependency conflicts are encountered._

* RHEL (10.0, 10.2)
  ```shell
  sudo yum install -y tar wget curl lsof which fontconfig
  ```

* SLES 15 SP7
  ```shell
  sudo zypper install -y tar wget curl lsof which gawk fontconfig dejavu-fonts
  ```

* SLES 16
  ```shell
  sudo zypper update -y
  sudo zypper install -y tar wget curl lsof which gawk fontconfig dejavu-fonts
  ```

* Ubuntu (22.04, 24.04)
  ```shell
  sudo apt-get update
  sudo apt-get install -y tar wget curl lsof coreutils fontconfig
  ``` 

### 2. Install Java

* With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9).
  * Download and install IBM Semeru Runtime (Java 21 or Java 25) on all above mentioned distributions from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
    
* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
  * Download and install Eclipse Adoptium Temurin Runtime (Java 21 or Java 25) on all above mentioned distributions from [here](https://adoptium.net/temurin/releases/).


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
    sudo apt-get install -y openjdk-25-jre
    ```
_**Note:** Versions (v21.0.13.10 and v25.0.5.10) of IBM Semeru Runtime and (v21.0.13.1_2 and v25.0.5.1_2) of Adoptium Temurin Runtime were used at the time of creation of these instructions_

### 3. Set environment variables
```bash
export JAVA_HOME=<path to Java installation directory>
export PATH=$JAVA_HOME/bin:$PATH
```

### 4. Start Jenkins server (Optional)
```bash
java -jar jenkins.war
```
For more details, refer to the official Jenkins documentation [here](https://www.jenkins.io/doc/book/installing/war-file/#run-the-war-file).

### References:
- https://github.com/jenkinsci/jenkins.git
- https://jenkins.io/doc/book/installing/#war-file
