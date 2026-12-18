
# Building Apache Spark

The instructions provided below specify the steps to build [Apache Spark](https://spark.apache.org/) version 4.3.0 in Standalone Mode on Linux on IBM Z for the following distributions:


* RHEL (9.6, 9.8, 10.0, 10.2)
* SLES (15 SP7, 16)
* Ubuntu (22.04, 24.04)

Limitation: Hive does not currently fully support big-endian systems. The use of this component should be avoided.

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

* _On RHEL 10.0, use the RHEL 10.0 EUS repositories (`rhel-10-for-s390x-baseos-eus-rpms`, `rhel-10-for-s390x-appstream-eus-rpms`, `codeready-builder-for-rhel-10-s390x-eus-rpms`) with the release set to 10.0 (`echo 10.0 | sudo tee /etc/dnf/vars/releasever`). The default repositories serve RHEL 10.1+ packages, which leave `rpm` broken (newer `rpm-sequoia` with an older `openssl-libs`) when installing `Development Tools`._

## 1. Build using script

If you want to build Spark using manual steps, go to STEP 2.

Use the following commands to build Spark using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/ApacheSpark). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheSpark/4.3.0/build_spark.sh

# Build Spark
bash build_spark.sh   [Provide -h option to print help menu]
```

If the build completes successfully, go to STEP 5. In case of error, check logs for more details or go to STEP 2 to follow manual build steps.

## 2. Build Prerequisites for Apache Spark

### 2.1. Install the dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

* RHEL (9.6, 9.8, 10.0, 10.2)

  ```bash
  sudo yum groupinstall -y 'Development Tools'
  sudo yum install -y --allowerasing rpmdevtools wget tar git libtool autoconf make curl python3 flex gcc redhat-rpm-config rpm-build pkgconfig gettext automake gdb bison gcc-c++ binutils procps-ng zip util-linux
  sudo yum install -y python-unversioned-command
  sudo yum install -y python3.12     # RHEL 9.x only, needed only to run the test cases (see STEP 4)
  ```

* SLES (15 SP7, 16)

  ```bash
  sudo zypper install -y wget tar git libtool autoconf curl gcc make gcc-c++ zip unzip gzip gawk python3 procps util-linux
  sudo zypper install -y python311   # SLES 15 SP7 only, needed only to run the test cases (see STEP 4)
  ```

* Ubuntu (22.04, 24.04)

  ```bash
  sudo apt-get update
  sudo DEBIAN_FRONTEND=noninteractive apt-get install -y wget tar git libtool autoconf build-essential curl apt-transport-https cmake python3 python-is-python3 procps zip bsdutils
  ```

### 2.2. Install Java

  * Install Java 8 (required for building LevelDB JNI):

  ```bash
  cd "${SOURCE_ROOT}"
  curl -SL -o jdk8.tar.gz "https://github.com/ibmruntimes/semeru8-binaries/releases/download/jdk-8.0.512.0/ibm-semeru-open-jdk_s390x_linux_8.0.512.0.tar.gz"
  sudo mkdir -p /opt/openjdk/8/
  sudo tar -zxf jdk8.tar.gz -C /opt/openjdk/8/ --strip-components 1
  ```

  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 17 or 21) from [here](https://adoptium.net/temurin/releases/).

  * With OpenJDK 17
    * RHEL (9.6, 9.8)
    ```bash
    sudo yum install -y java-17-openjdk java-17-openjdk-devel
    ```
    * SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y java-17-openjdk java-17-openjdk-devel
    ```
    * Ubuntu (22.04, 24.04)
    ```bash
    sudo DEBIAN_FRONTEND=noninteractive apt-get install -y openjdk-17-jdk
    ```

  * With OpenJDK 21
    * RHEL (9.6, 9.8, 10.0, 10.2)
    ```bash
    sudo yum install -y java-21-openjdk java-21-openjdk-devel
    ```
    * SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y java-21-openjdk java-21-openjdk-devel
    ```
    * Ubuntu (22.04, 24.04)
    ```bash
    sudo DEBIAN_FRONTEND=noninteractive apt-get install -y openjdk-21-jdk
    ```

  _**Note:** At the time of creation of these build instructions, Apache Spark version 4.3.0 was verified with OpenJDK 17, 21 (latest distro provided version) and Eclipse Adoptium Temurin Runtime (`build 17.0.21.1+2, 21.0.9+10`) on all above distributions._

  _**Note:** RHEL 10 does not provide an OpenJDK 17 package. Use Eclipse Adoptium Temurin Runtime 17 or OpenJDK 21 on RHEL 10.0 and 10.2._

### 2.3. Set JAVA_HOME and PATH

 ```bash
  export JAVA_HOME=/<Path to Java>/
  export PATH="${JAVA_HOME}/bin:${PATH}"
 ```

### 2.4. Install Maven

  ```bash
  cd "${SOURCE_ROOT}"
  wget https://archive.apache.org/dist/maven/maven-3/3.8.9/binaries/apache-maven-3.8.9-bin.tar.gz
  tar -xzf apache-maven-3.8.9-bin.tar.gz
  ```

### 2.5. Build LevelDB JNI

* Download and configure Snappy

  ```bash
  cd "${SOURCE_ROOT}"
  wget https://github.com/google/snappy/releases/download/1.1.4/snappy-1.1.4.tar.gz
  tar -zxvf snappy-1.1.4.tar.gz
  export SNAPPY_HOME="${SOURCE_ROOT}/snappy-1.1.4"
  cd "${SNAPPY_HOME}"
  ./configure --disable-shared --with-pic
  make
  sudo make install
  ```

* Download the source code for LevelDB and LevelDB JNI

  ```bash
  cd "${SOURCE_ROOT}"
  git clone -b s390x https://github.com/linux-on-ibm-z/leveldb.git
  git clone -b leveldbjni-1.8-s390x https://github.com/linux-on-ibm-z/leveldbjni.git
  ```

* Set the environment variables

  ```bash
  export LEVELDB_HOME="${SOURCE_ROOT}/leveldb"
  export LEVELDBJNI_HOME="${SOURCE_ROOT}/leveldbjni"
  export LIBRARY_PATH="${SNAPPY_HOME}"
  export C_INCLUDE_PATH="${LIBRARY_PATH}"
  export CPLUS_INCLUDE_PATH="${LIBRARY_PATH}"
  ```

* Apply the LevelDB patch

  ```bash
  cd "${LEVELDB_HOME}"
  git apply "${LEVELDBJNI_HOME}/leveldb.patch"
  make libleveldb.a
  ```

* Build the jar file

  ```bash
  cd "${LEVELDBJNI_HOME}"
  JAVA_HOME="/opt/openjdk/8/" PATH="/opt/openjdk/8/bin/:${SOURCE_ROOT}/apache-maven-3.8.9/bin:${PATH}" mvn -B clean install -P download -Plinux64-s390x -DskipTests
  JAVA_HOME="/opt/openjdk/8/" PATH="/opt/openjdk/8/bin/:${SOURCE_ROOT}/apache-maven-3.8.9/bin:${PATH}" jar -xvf "${LEVELDBJNI_HOME}/leveldbjni-linux64-s390x/target/leveldbjni-linux64-s390x-1.8.jar"
  export LD_LIBRARY_PATH="${LEVELDBJNI_HOME}/META-INF/native/linux64/s390x${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}"
  ```

### 2.6. Build AirCompressor

```bash
cd "${SOURCE_ROOT}"
git clone -b "2.0.3" --single-branch https://github.com/airlift/aircompressor.git
cd aircompressor
curl -sSL "https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheSpark/4.3.0/patch/aircompressor.diff" | git apply -
rm -f .mvn/maven.config
PATH="${SOURCE_ROOT}/apache-maven-3.8.9/bin:${PATH}" mvn install -B -V -DskipTests -Dair.check.skip-all
```

### 2.7. Set Environment Variables

```bash
export LANG="C.UTF-8"
```

## 3. Build Apache Spark

### 3.1. Clone Spark Repository

```bash
cd "${SOURCE_ROOT}"
git clone -b v4.3.0 --depth 1 https://github.com/apache/spark.git
```

### 3.2. Apply Patches to Fix Known Issues

```bash
cd "${SOURCE_ROOT}/spark"
curl -sSL "https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheSpark/4.3.0/patch/spark.diff" | git apply -
curl -sSL "https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheSpark/4.3.0/patch/disabledTests.diff" | git apply -
```

### 3.3. Build Spark

```bash
cd "${SOURCE_ROOT}/spark"
export MAVEN_OPTS="-Xss64m -Xmx2g -XX:ReservedCodeCacheSize=1g"
export SPARK_ANSI_SQL_MODE=false
./build/mvn -B -DskipTests clean install
```

_**Note:** On RHEL with OpenJDK 21 (`java-21-openjdk-21.0.13.1`), the C2 JIT compiler crashes (SIGSEGV) while compiling Spark. Run the build (and the tests in STEP 4) with the C1 JIT only by exporting the following before the `./build/mvn` command:_

```bash
export JAVA_TOOL_OPTIONS='-XX:TieredStopAtLevel=1 -XX:ReservedCodeCacheSize=256m'
```

## 4. Run the test cases (Optional)

  ```bash
  # PySpark tests need Python 3.10 or later as "python3". On RHEL 9.x and SLES 15 SP7, put the
  # newer Python installed in STEP 2.1 first in PATH for the test run (skip this on other distributions).
  mkdir -p "${SOURCE_ROOT}/pybin"
  ln -sf "$(command -v python3.12 || command -v python3.11)" "${SOURCE_ROOT}/pybin/python3"
  ln -sf "$(command -v python3.12 || command -v python3.11)" "${SOURCE_ROOT}/pybin/python"
  export PATH="${SOURCE_ROOT}/pybin:${PATH}"
  export PYSPARK_PYTHON=python3

  # Distro OpenJDKs use the system zlib, which uses hardware deflate on s390x; use software deflate for the tests.
  export DFLTCC=0

  # Fix for TTY related issues when launching the Ammonite REPL in tests.
  ORIG_TERM="$TERM"
  export TERM=vt100
  export MAVEN_OPTS="-Xss64m -Xmx2g -XX:ReservedCodeCacheSize=1g"
  export SPARK_ANSI_SQL_MODE=false

  cd "${SOURCE_ROOT}/spark"
  script -qefc "./build/mvn -B test -fn -pl '!sql/hive'" /dev/null

  export TERM="$ORIG_TERM"

  # There are TTY related issues when launching the Ammonite REPL in tests so try to reset to sane values.
  stty sane || true
  ```

_**Note:** The `sql/hive` module is excluded from test runs because Hive does not currently support big-endian systems._

_**Note:** Some test cases have been observed to fail intermittently. They should pass on rerun. Examples: `Tasks launched should always be cancelled`, `Binary arithmetic`, `TTL after restart` (TransformWithState TTL suites), `scheduler maintenance triggerNow` (StateStoreDecoupledMaintenanceSuite) and `SPARK-46957`._

To run an individual scala test:

  ```bash
  cd "${SOURCE_ROOT}/spark"
  build/mvn -pl :spark-connect_2.13 -Dtest=none -Dsuites="org.apache.spark.sql.connect.execution.ReattachableExecuteSuite @reattach after connection expired" test
  ```

To run an individual java test:

  ```bash
  cd "${SOURCE_ROOT}/spark"
  build/mvn -pl :spark-streaming_2.13 -Dtest="org.apache.spark.streaming.JavaMapWithStateSuite#testBasicFunction" -DwildcardSuites=none test
  ```

_**Note:** Some tests have been disabled because they load native-endian files that were generated on a little-endian system. Apache DataSketches (theta/kll/tuple sketch functions) does not support big-endian, so those tests are skipped with `assume(LITTLE_ENDIAN)`. The DataSketches SQL query tests (`kllquantiles.sql`, `thetasketch.sql`, `tuplesketch.sql`) are added to the `SQLQueryTestSuite` ignore list. The `ExpressionInfoSuite` "check outputs of expression examples" test skips DataSketches expressions on big-endian._

_**Note:** Streaming state format V4 (StreamingJoinStateManager) and FlatMapGroupsWithState state format version 1 with timeout are not compatible with big-endian byte ordering and are skipped on s390x. Snapshot lag metrics with changelog checkpointing (both RocksDB and HDFS-backed providers) also produce incorrect values on big-endian and are skipped._

_**Note:** Pipeline tests in `sql/connect/server` (`EndToEndAPISuite`, `PythonPipelineSuite`) require pyarrow which has no pre-built wheels for s390x. These suites are skipped with `assume(LITTLE_ENDIAN)`. All non-Pipeline tests in the module pass._

_**Note:** The following suites are reported as aborted in the test summary because all of their tests are skipped on big-endian: `StateStoreInstanceMetricSuite`, `StateStoreInstanceMetricSuiteWithRowChecksum`, `StateDataSourceTransformWithStateSuiteCheckpointV2`, `StateDataSourceTransformWithStateSuiteWithRowChecksum`, `StateStoreCompatibilitySuite`, `RocksDBWithCheckpointV2StateDataSourceReaderSuite`, `RocksDBWithCheckpointV2StateDataSourceChangeDataReaderSuite`, `ApproxTopKSuite`, `StreamingStateStoreFormatCompatibilitySuite`, `PythonPipelineSuite` and `EndToEndAPISuite`._

_**Note:** PySpark in Spark 4.3.0 requires Python 3.10 or later. On distributions with older Python (RHEL 9.x with Python 3.9, SLES 15 SP7 with Python 3.6), the `PythonUDTFSuite` and the `udtf.sql` SQL query tests fail unless a newer Python is used for the test run as shown above._

_**Note:** Some tests may fail with distro provided OpenJDK JVMs due to system wide `crypto-policy` settings on RHEL and SLES._

If a test fails with an exception like:

```txt
java.security.cert.CertPathValidatorException: Algorithm constraints check failed on keysize limits: RSA 1024 bit key used with certificate: CN=spark, OU=spark, O=spark, L=spark, ST=spark, C=spark
```

set the `crypto-policy` to `LEGACY` with the command `update-crypto-policy --set LEGACY` and rerun the test.

If test `SPARK-47788: Ensure hash function for streaming stateful ops is compatibility across Spark versions` fails, then generate the golden file and re-run the test as described in [StreamingQueryHashPartitionVerifySuite](https://github.com/apache/spark/blob/v4.3.0/sql/core/src/test/scala/org/apache/spark/sql/streaming/StreamingQueryHashPartitionVerifySuite.scala).

## 5. Start Apache Spark Shell (Optional)

```bash
cd "${SOURCE_ROOT}/spark"
./bin/spark-shell
  ```

## References:

* <https://spark.apache.org/docs/4.3.0/building-spark.html>
* <https://spark.apache.org/docs/4.3.0/spark-standalone.html>
* <https://spark.apache.org/developer-tools.html#individual-tests>
* https://spark.apache.org/docs/latest/quick-start.html
