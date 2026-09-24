# Building Apache Cassandra

The instructions provided below specify the steps to build [Apache Cassandra](http://cassandra.apache.org/) version 5.0.9 on Linux on IBM Z for the following distributions:

- RHEL (8.10, 9.6, 9.7, 9.8)
- SLES (15 SP7, 16)
- Ubuntu (22.04, 24.04)

The binary for Apache Cassandra version 5.0.9 can be downloaded from [here](http://cassandra.apache.org/download/). Binary works for basic operations however it might not work for some functionality like auditlogging as it uses chronicle packages which needs s390x support.
Please note that starting of server as mentioned in Step 3 below is the only verification performed on the binary.

_**General Notes:**_

- _When following the steps below please use a standard permission user unless otherwise specified._
- _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build and Install Apache Cassandra

### 1.1. Build using script

If you want to build Cassandra using manual steps, go to STEP 1.2.

Use the following commands to build Cassandra using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/ApacheCassandra). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheCassandra/5.0.9/build_cassandra.sh

# Build Cassandra
bash build_cassandra.sh   [Provide -j for java to use [OpenJDK11, Temurin11, OpenJDK17, Temurin17], -t for executing build with tests]

```

If the build completes successfully, go to STEP 3. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

### 1.2. Install dependencies

```shell
export SOURCE_ROOT=/<source_root>/
```

- RHEL 8.10

  ```shell
  sudo yum install -y curl git which gcc-c++ make automake autoconf libtool libstdc++ tar wget patch words libXt-devel libX11-devel unzip procps gawk maven cmake golang
  sudo yum install -y gcc-toolset-11 gcc-toolset-11-gcc gcc-toolset-11-gcc-c++ gcc-toolset-11-libatomic-devel gcc-toolset-11-libstdc++-devel
  ```

- RHEL (9.6, 9.7, 9.8)
  ```shell
  sudo yum install -y curl ant junit ant-junit git which gcc-c++ make automake autoconf libtool libstdc++ libstdc++-static.s390x tar wget patch words libXt-devel libX11-devel texinfo unzip maven procps gawk cmake golang
  ```
- SLES 15 SP7
  ```shell
  sudo zypper install -y gzip curl git which make wget tar zip unzip gcc14 gcc14-c++ patch libtool automake autoconf ccache xorg-x11-devel alsa-devel cups-devel glibc-locale libstdc++-devel libXt-devel libX11-devel texinfo python311-devel maven cmake go
    sudo ln -sf /usr/bin/gcc-14 /usr/bin/gcc
    sudo ln -sf /usr/bin/g++-14 /usr/bin/g++
    export CC=/usr/bin/gcc
    export CXX=/usr/bin/g++
  ```
- SLES 16
  ```shell
  sudo zypper install -y gzip curl git which make wget tar zip unzip patch libtool automake autoconf ccache xorg-x11-util-devel alsa-devel cups-devel glibc-locale libstdc++-devel libXt-devel libX11-devel texinfo maven cmake go clang-tools libtirpc-devel
    sudo zypper install -y gcc13 gcc13-c++
    sudo ln -sf /usr/bin/gcc-13 /usr/bin/gcc
    sudo ln -sf /usr/bin/g++-13 /usr/bin/g++
    export CC=/usr/bin/gcc
    export CXX=/usr/bin/g++
  ```
- Ubuntu 22.04
  ```shell
  sudo apt-get install -y curl ant ant-optional junit git tar g++ make automake autoconf libtool wget patch libx11-dev libxt-dev pkg-config texinfo locales-all unzip python3-dev maven cmake golang
  ```

- Ubuntu 24.04
  ```shell
  sudo apt-get install -y curl ant ant-optional junit git tar g++ make automake autoconf libtool wget patch libx11-dev libxt-dev pkg-config texinfo locales-all unzip maven cmake golang
  ```
### 1.3. Install python (Except Ubuntu 22.04 and RHEL 9.8)
```shell
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Python3/3.11.0/build_python3.sh
bash build_python3.sh -y
```
### 1.4. Install maven (Only for RHEL 8.x)
```shell
cd $SOURCE_ROOT
wget https://archive.apache.org/dist/maven/maven-3/3.9.9/binaries/apache-maven-3.9.9-bin.tar.gz
tar -zxf apache-maven-3.9.9-bin.tar.gz
export PATH=$SOURCE_ROOT/apache-maven-3.9.9/bin:$PATH
export MAVEN_OPTS="-Xmx2048m -Xss8m"
```
### 1.5. Install netty-tcnative

```shell
cd $SOURCE_ROOT
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheCassandra/5.0.9/patch/build_netty.sh
bash build_netty.sh -y  # Provide -j for java to use [OpenJDK11, Temurin11, OpenJDK17, Temurin17]
```

### 1.6. Install Java

- With Eclipse Adoptium Temurin Runtime

  - Download and install Eclipse Adoptium Temurin Runtime (Java 11 or 17) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

- With OpenJDK 11
  - RHEL
    ```bash
    sudo yum install -y java-11-openjdk-devel
    ```
  - SLES 15 SP7
    ```bash
    sudo zypper install -y java-11-openjdk-devel
    ```
  - Ubuntu
    ```bash
    sudo apt-get install -y openjdk-11-jdk
    ```

- With OpenJDK 17
  - RHEL
    ```bash
    sudo yum install -y java-17-openjdk-devel
    ```
  - SLES
    ```bash
    sudo zypper install -y java-17-openjdk-devel
    ```
  - Ubuntu
    ```bash
    sudo apt-get install -y openjdk-17-jdk
    ```

_**Note:**_ 
* Version `jdk-11.0.22+7` and `jdk-17.0.13+11` was used for Eclipse Adoptium Temurin Runtime while verifying these instructions.
* SLES 16 does not support OpenJDK 11.

### 1.7. Set JAVA_HOME

```shell
export JAVA_HOME=/<path to java>/
export PATH=$JAVA_HOME/bin:$PATH
```
### 1.8. Build amazon-corretto-crypto-provider

```shell
source /opt/rh/gcc-toolset-11/enable #Only for RHEL 8.x
cd $SOURCE_ROOT
git clone https://github.com/corretto/amazon-corretto-crypto-provider.git
cd amazon-corretto-crypto-provider
git checkout 2.4.1
git submodule update --init --recursive
cd aws-lc
mkdir build
cd build

# Only for older SLES 15 SP7
cmake .. \
  -DCMAKE_BUILD_TYPE=Release \
  -DTARGET_ARCH=s390x \
  -DBUILD_TESTING=OFF \
  -DAWSLC_ENABLE_TESTING=OFF \
  -DCMAKE_C_FLAGS="-Wno-stringop-overflow" \
  -DCMAKE_SHARED_LINKER_FLAGS="-Wl,-z,noexecstack"

# Only for SLES 16
cmake .. \
  -DCMAKE_BUILD_TYPE=Release \
  -DTARGET_ARCH=s390x \
  -DCMAKE_C_FLAGS="-Wno-string-compare" \
  -DCMAKE_CXX_FLAGS="-Wno-stringop-overflow -Wno-array-bounds" \
  -DCMAKE_SHARED_LINKER_FLAGS="-Wl,-z,noexecstack"

# For other distributions (RHEL, older Ubuntu versions)
cmake .. \
  -DCMAKE_BUILD_TYPE=Release \
  -DTARGET_ARCH=s390x \
  -DCMAKE_C_FLAGS="-Wno-string-compare"

make -j"$(nproc)"
cd $SOURCE_ROOT/amazon-corretto-crypto-provider

# SLES 16 only:
./gradlew build -Pclassifier=linux-s390x -x test -PskipNativeTests -x spotlessCppCheck -x spotlessCpp

# All other distros:
./gradlew build -Pclassifier=linux-s390x -x test -PskipNativeTests

mvn install:install-file \
-Dfile=build/lib/AmazonCorrettoCryptoProvider.jar \
-DgroupId=software.amazon.cryptools \
-DartifactId=AmazonCorrettoCryptoProvider \
-Dversion=2.4.1 \
-Dclassifier=linux-s390_64 \
-Dpackaging=jar

export CLASSPATH=$CLASSPATH:$CURDIR/amazon-corretto-crypto-provider/build/lib/AmazonCorrettoCryptoProvider.jar
```

### 1.9. Build netty

```bash
cd $SOURCE_ROOT
git clone -b netty-4.1.119.Final https://github.com/netty/netty.git
cd netty
sed -i 's/2.0.71/2.0.70/g' pom.xml
mvn install -DskipTests -Dmaven.javadoc.skip=true -Dos.detected.classifier=linux-s390_64-fedora #only for RHEL
/usr/share/maven/bin/mvn install -DskipTests -Dmaven.javadoc.skip=true -Dos.detected.classifier=linux-s390_64-suse #only for sles-16.0
mvn install -DskipTests -Dmaven.javadoc.skip=true -Dos.detected.classifier=linux-s390_64-suse #only for sles
mvn install -DskipTests -Dmaven.javadoc.skip=true #only for ubuntu (22.04, 24.04)
```

### 1.10. Install Ant (Only for RHEL 8.x and SLES)

```bash
cd $SOURCE_ROOT
export ANT_HOME=/opt/ant
sudo mkdir -p "$ANT_HOME"
curl -SL -o ant.tar.gz https://archive.apache.org/dist/ant/binaries/apache-ant-1.10.4-bin.tar.gz
sudo tar -xvf ant.tar.gz -C "$ANT_HOME" --strip-components=1
export PATH=$ANT_HOME/bin:$PATH
```

### 1.11. Set environment variables

```bash
export LANG="en_US.UTF-8"
export JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF8"
export LD_LIBRARY_PATH=$SOURCE_ROOT/netty-tcnative/boringssl-static/target/native-jar-work/META-INF/native/:$SOURCE_ROOT/netty/transport-native-epoll/target/classes/META-INF/native/
```

Create the necessary links

```bash
# For SLES 16
sudo /usr/sbin/ldconfig
sudo /usr/sbin/ldconfig /usr/local/lib64

# For other distributions
sudo ldconfig
sudo ldconfig /usr/local/lib64
```

### 1.12. Download Apache Cassandra source code

```bash
cd $SOURCE_ROOT/
git clone -b cassandra-5.0.9 https://github.com/apache/cassandra.git
cd cassandra
curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheCassandra/5.0.9/patch/cassandra.patch | git apply
```

### 1.13. Build

```bash
cd $SOURCE_ROOT/cassandra
ant
```

Copy cassandra to /usr/local/

```bash
sudo cp -r "$SOURCE_ROOT/cassandra" "/usr/local/"
export PATH=/usr/local/cassandra/bin:$PATH
```

## 2. Run test suite (Optional)

```bash
cd $SOURCE_ROOT/cassandra/
ant test
```

**Note:**  
1: If build fails with JavaHeap size issue then set `ANT_OPTS="-Xms4G -Xmx4G"`

2: In case `AuditLoggerTest` test fails , delete file `./audit/metadata.cq4t` and re-run the test.

3:  In case `ViewPKTest` test fails add the `TIMESTAMP` as follows:

```bash
sed -i '468s/?)/?) USING TIMESTAMP 1000/' test/unit/org/apache/cassandra/cql3/ViewPKTest.java
sed -i '473s/SET/USING TIMESTAMP 2000 SET/' test/unit/org/apache/cassandra/cql3/ViewPKTest.java
sed -i '/name="test.timeout"/ s/value.*/value="1000000" \/>/' "${SOURCE_ROOT}/cassandra/build.xml"
```

4: `CompactionTaskTest` and `ProxyHandlerConnectionsTest` are observed to be flaky. They will pass on a couple of individual re-runs.

5: To run individual test, use following command:

```bash
ant test -Dtest.name=xxx
```

For example, if org.apache.cassandra.io.sstable.IndexSummaryManagerTest fails, you can execute the individual test by:

```bash
ant test -Dtest.name=IndexSummaryManagerTest
```

## 3. Start Cassandra Server (Optional)

```bash
cassandra -f
```

_**Note:** In case of an error `no permission to create directory /usr/local/cassandra/bin/../data/data`, modify the ownership as follows:_

```bash
   sudo chown -R "$USER" "/usr/local/cassandra"
```

Start an interactive client as follows in another session after the server is ready

    cqlsh
    Connected to Test Cluster at 127.0.0.1:9042
    [cqlsh 6.2.0 | Cassandra 5.0.9-SNAPSHOT | CQL spec 3.4.7 | Native protocol v5]
    Use HELP for help.

Type in the following commands:
```
cqlsh> SELECT cluster_name, listen_address FROM system.local;

 cluster_name | listen_address
--------------+----------------
 Test Cluster |     127.0.0.1

(1 rows)

cqlsh> -- Create a keyspace
cqlsh> CREATE KEYSPACE IF NOT EXISTS store WITH REPLICATION = { 'class' : 'SimpleStrategy', 'replication_factor' : '1' };

cqlsh> -- Create a table
cqlsh> CREATE TABLE IF NOT EXISTS store.shopping_cart (
     userid text PRIMARY KEY,
     item_count int,
     last_update_timestamp timestamp
     );

cqlsh> -- Insert some data
cqlsh> INSERT INTO store.shopping_cart
     (userid, item_count, last_update_timestamp)
     VALUES ('9876', 2, toTimeStamp(now()));
cqlsh> INSERT INTO store.shopping_cart
     (userid, item_count, last_update_timestamp)
     VALUES ('1234', 5, toTimeStamp(now()));

cqlsh> SELECT * FROM store.shopping_cart;

 userid | item_count | last_update_timestamp
--------+------------+---------------------------------
   1234 |          5 | 2025-11-05 10:36:46.975000+0000
   9876 |          2 | 2025-11-05 10:36:41.150000+0000

(2 rows)
cqlsh>
```

If your session looks similar to what's above, your single node cluster is operational!

## References:

- http://cassandra.apache.org/
- https://cassandra.apache.org/doc/latest/cassandra/getting_started/index.html
- https://cassandra.apache.org/doc/latest/cassandra/getting_started/querying.html
