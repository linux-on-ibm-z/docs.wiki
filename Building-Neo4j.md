# Building Neo4j

### **_General Notes:_**
* _When following the steps below, please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

_**Note:** Neo4j version 5.26.35 was verified at the time of the creation of these instructions_

## 1. Install dependencies

```shell
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/dockerfile-examples/master/Neo4j"
```

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
   ```
   sudo yum install -y git wget curl tar
   ```

* SLES (15 SP7, 16)
   ```
   sudo zypper install -y git wget curl tar
   ```

* Ubuntu (22.04, 24.04)
   ```
   sudo apt-get update
   sudo apt install -y git wget curl tar
   ```

* Install Maven
   ```shell
   cd $SOURCE_ROOT
   wget https://archive.apache.org/dist/maven/maven-3/3.9.12/binaries/apache-maven-3.9.12-bin.tar.gz
   tar -zxf apache-maven-3.9.12-bin.tar.gz
   export PATH=$SOURCE_ROOT/apache-maven-3.9.12/bin:$PATH
   export MAVEN_OPTS="-Xmx2048m -Xss8m -XX:TieredStopAtLevel=1 -XX:ReservedCodeCacheSize=256m"
   ```

## 2. Install Java

* With OpenJDK 17
  * RHEL (8.10, 9.6, 9.8)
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
  * SLES (15 SP7, 16.0)
    ```bash
    sudo zypper install -y --auto-agree-with-licenses java-21-openjdk java-21-openjdk-devel
    ```
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-21-jdk
    ```

 _**Note:** Versions (v17.0.20.1 and v21.0.9) of OpenJDK were used at the time of the creation of these instructions._

## 3. Set Environment variables

   ```shell
   export JAVA_HOME=<path to installed java>
   export PATH=$JAVA_HOME/bin:$PATH
   ```

## 4. Build Neo4j
   ```shell
   cd $SOURCE_ROOT
   git clone -b 5.26.35 https://github.com/neo4j/neo4j.git
   cd neo4j
   curl -sSL $PATCH_URL/neo4j.patch | git apply -
   mvn spotless:apply
   mvn clean install -DskipTests
   ```

   The resulting binary tarball can be found in `$SOURCE_ROOT/neo4j/packaging/standalone/target`.

## 5. Run test (optional)
   ```shell
   cd $SOURCE_ROOT/neo4j
   mvn install -fn -B -V
   ```

_**Note:** Test failures are observed in neo4j/community/community-it/bolt-it module as it uses hard coded x86 specific test data._
* `Neo4j - Community Bolt Integration Tests`


## 6. Start server (Optional)

Extract binary tarball to `$SOURCE_ROOT`:
```shell
cd $SOURCE_ROOT
tar zxf $SOURCE_ROOT/neo4j/packaging/standalone/target/<Neo4j_tarball> -C $SOURCE_ROOT
export NEO4J_HOME=$SOURCE_ROOT/<Neo4j_binary_folder>
wget https://repo1.maven.org/maven2/org/neo4j/client/neo4j-browser/5.24.0/neo4j-browser-5.24.0.jar \
  -P $NEO4J_HOME/lib
```

Please refer to [Neo4j docs](https://neo4j.com/docs/operations-manual/5/installation/linux/tarball/) for starting the server.

## References:
- https://neo4j.com/
- https://github.com/neo4j/neo4j#dependencies
- https://github.com/neo4j/neo4j#building-neo4j
- https://github.com/neo4j/neo4j#running-neo4j
