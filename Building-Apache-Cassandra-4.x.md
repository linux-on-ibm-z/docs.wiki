# Building Apache Cassandra

The instructions provided below specify the steps to build [Apache Cassandra](http://cassandra.apache.org/) version 4.1.12 on Linux on IBM Z for the following distributions:

- RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
- SLES (15 SP7, 16)
- Ubuntu (22.04, 24.04)

The binary for Apache Cassandra version 4.1.12 can be downloaded from [here](http://cassandra.apache.org/download/). Binary works for basic operations however it might not work for some functionality like auditlogging as it uses chronicle packages which needs s390x support.
Please note that starting of server as mentioned in Step 3 below is the only verification performed on the binary.

_**General Notes:**_

- _When following the steps below please use a standard permission user unless otherwise specified._
- _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### 1. Build and Install Apache Cassandra

#### 1.1. Build using script

If you want to build Cassandra using manual steps, go to STEP 1.2.

Use the following commands to build Cassandra using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/ApacheCassandra). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheCassandra/4.1.12/build_cassandra.sh

# Build Cassandra
bash build_cassandra.sh   [Provide -j for java to use [Temurin11, OpenJDK11], -t for executing build with tests]

```

If the build completes successfully, go to STEP 3. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2. Install dependencies

```shell
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheCassandra/4.1.12/patch"
```

- RHEL 8.10

  ```shell
  sudo yum install -y curl git which gcc-c++ make automake autoconf libtool libstdc++ tar wget patch words libXt-devel libX11-devel unzip python39-devel procps gawk maven
  ```
- RHEL (9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
  ```shell
  sudo yum install -y curl ant junit ant-junit git which gcc-c++ make automake autoconf libtool libstdc++ tar wget patch words libXt-devel libX11-devel texinfo unzip python3-devel maven procps gawk
  ```
- SLES (15 SP7, 16)
  ```shell
  sudo zypper install -y gzip curl git which make wget tar zip unzip cmake gcc-c++ patch procps libtool automake autoconf ccache libX11-devel libXext-devel libXrender-devel libXt-devel alsa-devel cups-devel glibc-locale-base libstdc++-devel texinfo python3-devel maven
  ```
- Ubuntu 22.04
  ```shell
  sudo apt-get install -y curl ant ant-optional junit git tar g++ make automake autoconf libtool wget patch libx11-dev libxt-dev pkg-config texinfo locales-all unzip python3-dev maven
  ```
- Ubuntu 24.04
  ```shell
  sudo apt-get install -y curl ant ant-optional junit git tar g++ make automake autoconf libtool wget patch libx11-dev libxt-dev pkg-config texinfo locales-all unzip maven 
  ```  
#### 1.3. Install Python 3.11.4

Python 3.11.4 is required for `cqlsh` on RHEL 10.x, SLES 16 and Ubuntu 24.04.

- RHEL 10.x

  ```shell
  sudo yum install -y gcc gcc-c++ make wget tar \
      openssl-devel bzip2-devel libffi-devel zlib-devel \
      xz-devel readline-devel sqlite-devel ncurses-devel
  ```

- SLES 16

  ```shell
  sudo zypper install -y \
      gcc gcc-c++ make wget tar \
      libopenssl-devel libbz2-devel libffi-devel \
      xz-devel readline-devel sqlite3-devel ncurses-devel
  ```

- Ubuntu 24.04

  ```shell
  sudo apt-get update
  sudo apt-get install -y gcc g++ libbz2-dev libdb-dev libffi-dev libgdbm-dev \
      liblzma-dev libncurses-dev libreadline-dev libsqlite3-dev libssl-dev \
      make tar tk-dev uuid-dev wget xz-utils zlib1g-dev
  ```

Build Python 3.11.4:

```shell
cd $SOURCE_ROOT
wget https://www.python.org/ftp/python/3.11.4/Python-3.11.4.tgz
tar -xzf Python-3.11.4.tgz
cd $SOURCE_ROOT/Python-3.11.4
./configure --prefix=/usr/local
make
sudo make altinstall
```

Set Python 3.11.4 for `cqlsh`:

```shell
export CQLSH_PYTHON=/usr/local/bin/python3.11
```

#### 1.4. Install netty-tcnative

```shell
cd $SOURCE_ROOT
wget -q "${PATCH_URL}/build_netty.sh"
bash build_netty.sh -y  # Provide -j for java to use [Temurin11, OpenJDK11]
```
_**Note:**_ OpenJDK11 is not supported on RHEL 10.x and SLES 16. Use Temurin11 on these distributions.

#### 1.5. Install Java

- With Eclipse Adoptium Temurin Runtime

  - Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

- With OpenJDK 11
  - RHEL (8.x and 9.x)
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

_**Note:**_ Version `jdk-11.0.27+6`  was used for Eclipse Adoptium Temurin Runtime while verifying these instructions.

#### 1.6. Set JAVA_HOME

```shell
export JAVA_HOME=/<path to java>/
export PATH=$JAVA_HOME/bin:$PATH
```

#### 1.7. Build netty

```bash
cd $SOURCE_ROOT
git clone -b netty-4.1.58.Final https://github.com/netty/netty.git
cd netty
curl -sSL ${PATCH_URL}/netty.patch | git apply
mvn -T 1C install -DskipTests -Dmaven.javadoc.skip=true
```

#### 1.8. Build Chronicle-bytes

```bash
cd $SOURCE_ROOT
git clone -b chronicle-bytes-2.20.111 https://github.com/OpenHFT/Chronicle-Bytes
cd Chronicle-Bytes
curl -sSL ${PATCH_URL}/bytes.patch | git apply
mvn -T 1C install -DskipTests -Dmaven.javadoc.skip=true
```

#### 1.9. Install Ant (Only for RHEL 8.x and SLES)

```bash
cd $SOURCE_ROOT
export ANT_HOME=/opt/ant
sudo mkdir -p "$ANT_HOME"
curl -SL -o ant.tar.gz https://archive.apache.org/dist/ant/binaries/apache-ant-1.10.4-bin.tar.gz
sudo tar -xvf ant.tar.gz -C "$ANT_HOME" --strip-components=1
export PATH=$ANT_HOME/bin:$PATH
```

#### 1.10. Set environment variables

```bash
export LANG="en_US.UTF-8"
export JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF8"
export CASSANDRA_USE_JDK11=true
export LD_LIBRARY_PATH=$SOURCE_ROOT/netty-tcnative/boringssl-static/target/native-jar-work/META-INF/native/:$SOURCE_ROOT/netty/transport-native-epoll/target/classes/META-INF/native/

# Required on RHEL 10.x, SLES 16 and Ubuntu 24.04
export CQLSH_PYTHON=/usr/local/bin/python3.11
```

Create the necessary links

```bash
sudo ldconfig
sudo ldconfig /usr/local/lib64
```

#### 1.11. Download Apache Cassandra source code

```bash
cd $SOURCE_ROOT/
git clone -b cassandra-4.1.12 https://github.com/apache/cassandra.git
cd cassandra
curl -sSL ${PATCH_URL}/cassandra.patch | git apply
# Only on RHEL 10.x, run:
sed -i 's/egrep -c/grep -E -c/g' conf/cassandra-env.sh
# Use JVM default for stack size
sed -i "/Xss/d" build.xml
sed -i "/Xss/d" conf/jvm-server.options
```

#### 1.12. Build

```bash
cd $SOURCE_ROOT/cassandra
ant
```

Copy cassandra to /usr/local/

```bash
sudo cp -r "$SOURCE_ROOT/cassandra" "/usr/local/"
export PATH=/usr/local/cassandra/bin:$PATH
```

### 2. Run test suite (Optional)

```bash
cd $SOURCE_ROOT/cassandra/
ant test
```

**Note:**  
1: If build fails with JavaHeap size issue then set `ANT_OPTS="-Xms4G -Xmx4G"`

2: In case `AuditLoggerTest` test fails , delete file `./audit/metadata.cq4t` and re-run the test.

3: Several timeout tests and related failures can be addressed by re-running tests after changing the `timeout` value as follows:

```bash
sed -i '/name="test.timeout"/ s/value.*/value="900000" \/>/' "${SOURCE_ROOT}/cassandra/build.xml"
```

4: To run individual test, use following command:

```bash
ant test -Duse_jdk11=true -Dtest.name=xxx
```

For example, if org.apache.cassandra.io.sstable.IndexSummaryManagerTest fails, you can execute the individual test by:

```bash
ant test -Duse_jdk11=true -Dtest.name=IndexSummaryManagerTest
```

### 3. Start Cassandra Server (Optional)

For instructions to start Cassandra and verify the server using `cqlsh`, refer to the official Apache Cassandra documentation:

- cqlsh: the CQL shell - https://cassandra.apache.org/doc/4.1/cassandra/tools/cqlsh.html
- Apache Cassandra Quickstart - https://cassandra.apache.org/doc/4.1/cassandra/getting_started/quickstart.html

## References:

- http://cassandra.apache.org/
- https://cassandra.apache.org/doc/latest/cassandra/getting_started/index.html
- https://cassandra.apache.org/doc/latest/cassandra/getting_started/querying.html
