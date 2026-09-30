# Building Logstash
The instructions provided below specify the steps to build [Logstash](https://www.elastic.co/products/logstash) version 9.5.4 on Linux on IBM Z for following distributions:
* RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
* SLES (15 SP7, 16)
* Ubuntu (22.04, 24.04)

### **_General Notes:_**
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build using script
If you want to build Logstash using manual steps, go to STEP 2.
Use the following commands to build Logstash using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Logstash). Please make sure you have wget installed.
```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Logstash/9.5.4/build_logstash.sh
# Build Logstash
bash build_logstash.sh [Provide -j (Temurin21|OpenJDK21) option for building with specific java]
```
If the build completes successfully, go to STEP 6. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## 2. Install dependencies
```bash
export SOURCE_ROOT=/<source_root>/
```
* RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
 
  ```bash
  sudo yum install -y gcc make tar wget
  ```
 
* SLES (15 SP7, 16)
 
  ```bash
  sudo zypper install -y gawk gcc gzip make tar wget
  ```
 
* Ubuntu (22.04, 24.04)
 
  ```bash
  sudo apt-get update
  sudo apt-get install -y gzip make tar curl wget
  ```
## 3. Install Java
* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 21) from [here](https://adoptium.net/temurin/releases/).
     
* With OpenJDK 21
  * RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
    ```bash
    sudo yum install -y java-21-openjdk-devel
    ```
  * SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y java-21-openjdk java-21-openjdk-devel
    ```
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-21-jre openjdk-21-jdk
    ```
_**Note:**_ Eclipse Adoptium Temurin Runtime Version `jdk-21.0.11+10`, OpenJDK 21 were used for verifying these instructions.

## 4. Set the environment variables for Java
```bash
export LS_JAVA_HOME=/<Path to JDK>/
export PATH=$LS_JAVA_HOME/bin:$PATH
```

## 5. Download and Install Logstash
 ```bash
cd $SOURCE_ROOT
wget https://artifacts.elastic.co/downloads/logstash/logstash-oss-9.5.4-linux-aarch64.tar.gz
sudo mkdir -p /usr/share/logstash
sudo tar -xzf logstash-oss-9.5.4-linux-aarch64.tar.gz -C /usr/share/logstash --strip-components 1
```

## 6. Verify (Optional)
Follow the official guide given [here](https://www.elastic.co/docs/reference/logstash/getting-started-with-logstash) to verify the installation.

## References:
- <https://www.elastic.co/products/logstash>
