# Building Apache Geode

### **_General Notes:_**

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Apache Geode binaries are available and can be downloaded from [here](https://geode.apache.org/releases/). To use these binaries, Java needs to be installed on mentioned distributions.

_**Note:** Apache Geode(v2.0.4) was verified at the time of creation of these instructions._

## 1. Install Prerequisites

```bash
export SOURCE_ROOT=/<source_root>/
```

* RHEL (8.10, 9.6, 9.8)

  ```bash
  sudo yum install -y wget unzip tar java-17-openjdk-devel
  ```

* RHEL (10.0, 10.2)

  ```bash
  sudo yum install -y wget unzip tar java-21-openjdk-devel
  ```

* SLES (15 SP7, 16)

  ```bash
  sudo zypper install -y wget unzip which tar gzip java-17-openjdk-devel
  ```

* Ubuntu (22.04, 24.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y wget unzip tar openjdk-17-jdk
  ```

## 2. Set Environment Variables

```bash
export JAVA_HOME=<path to java>
export PATH=$JAVA_HOME/bin:$PATH
```

## 3. Start a locator, server and create a region 

Extract binary tar to `/<source_root>/` and follow steps given below

```bash
export PATH=$SOURCE_ROOT/<apache_geode_binary_directory>/bin:$PATH
```

* Check installed Apache Geode version

  ```bash
  gfsh version
  ```

* To start locator and server, refer [this](https://github.com/apache/geode#geode-in-5-minutes).

## 4. Verification (Optional)

Refer this [example](https://github.com/apache/geode#geode-in-5-minutes) for verification. This example uses a Gradle build script, run following commands to install Gradle. 

  ```bash
  export SOURCE_ROOT=/<source_root>/
  export GRADLE_VERSION="9.4.1" # only for rhel-10.x
  export GRADLE_VERSION="7.3.3" # except for rhel-10.x
  cd $SOURCE_ROOT
  wget https://services.gradle.org/distributions/gradle-$GRADLE_VERSION-bin.zip
  unzip -q gradle-$GRADLE_VERSION-bin.zip
  export JAVA_HOME=<path to java>
  export PATH=$JAVA_HOME/bin:$PATH:$SOURCE_ROOT/gradle-$GRADLE_VERSION/bin
  ```

## References:
- https://geode.apache.org
- https://github.com/apache/geode/blob/rel/v2.0.4/README.md
