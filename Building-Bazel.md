# Building Bazel

Following instructions specify the steps to build [Bazel](http://bazel.io/) version 9.3.3 on Linux on IBM Z:

* Ubuntu (22.04, 24.04)

### _**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Building Bazel

### 1.1. Build using script

   If you'd like to build Bazel using the manual steps, please go to STEP 1.2.

   Use the following commands to build Bazel using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Bazel). Please make sure you have wget installed.

```shell
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/9.3.3/build_bazel.sh

# Build Bazel
bash build_bazel.sh   [Provide -t option for executing build with tests]
```

In case of any errors, check `logs` for more details or go to STEP 1.2 to follow the manual build steps.

### 1.2. Install dependencies  
* Set environment variable `SOURCE_ROOT`:
```shell
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/9.3.3/patch"
sudo apt-get update
source "/etc/os-release"
DISTRO="$ID-$VERSION_ID"
```

* Ubuntu 22.04
```shell
sudo apt-get install -y --no-install-recommends bind9-host build-essential coreutils curl dnsutils ed expect file git gnupg2 iproute2 iputils-ping mkisofs lcov less libssl-dev lsb-release netcat-openbsd zip zlib1g-dev unzip wget python3 gcc-11 g++-11 clang clang-tools-14 clang-format libclang-common-14-dev maven gcovr openjdk-17-jdk openjdk-21-jdk locales cmake golang-go
sudo ln -sf /usr/bin/python3 /usr/bin/python
sudo ln -sf /usr/bin/gcc-11 /usr/bin/gcc
sudo ln -sf /usr/bin/g++-11 /usr/bin/g++
sudo ln -sf /usr/bin/gcov-11 /usr/bin/gcov
```

* Ubuntu 24.04
```shell
sudo apt-get install -y --no-install-recommends bind9-host build-essential coreutils curl dnsutils ed file git iproute2 iputils-ping mkisofs less libssl-dev lsb-release netcat-openbsd openjdk-21-jdk-headless zip zlib1g-dev unzip wget python3 gcc-13 g++-13 cmake clang clang-tools-18 clang-format maven locales gcovr openjdk-17-jdk openjdk-21-jdk libclang-rt-dev golang-go
sudo ln -sf /usr/bin/python3 /usr/bin/python
sudo ln -sf /usr/bin/gcc-13 /usr/bin/gcc
sudo ln -sf /usr/bin/g++-13 /usr/bin/g++
sudo ln -sf /usr/bin/gcov-13 /usr/bin/gcov
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
```

### 1.3. Build Bazel

* Install and build Amazon Coretto:
```shell
cd $SOURCE_ROOT
git clone --recurse-submodules --depth 1 -b 2.4.1 https://github.com/corretto/amazon-corretto-crypto-provider.git
cd amazon-corretto-crypto-provider
JAVA_HOME=/usr/lib/jvm/java-17-openjdk-s390x ./gradlew :spotlessApply release -x test -x test_extra_checks -x test_integration -x test_integration_extra_checks -x coverage -x overkill
mvn install:install-file -Dfile=./build/lib/AmazonCorrettoCryptoProvider.jar -DgroupId=software.amazon.cryptools -DartifactId=AmazonCorrettoCryptoProvider -Dversion=2.4.1 -Dpackaging=jar -Dclassifier=linux-s390_64
```

**_Note_**: _Netty and netty-tcnative jar are needed to fix test case failures related to remote execution. If remote execution functionality is not required then go to "Set JAVA_HOME to JDK21 required for building Bazel" step._

* Install and build netty-tcnative 2.0.70:
```shell
cd $SOURCE_ROOT
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/netty-tcnative/2.0.70/build_netty.sh
if [[ $DISTRO =~ ^ubuntu-24\.04$ ]]; then
	sed -i "s/ubuntu-22.04/$DISTRO/g" build_netty.sh
        cd $SOURCE_ROOT
fi
bash build_netty.sh -y
export LD_LIBRARY_PATH=$SOURCE_ROOT/netty-tcnative/openssl-dynamic/target/native-build/.libs/:$LD_LIBRARY_PATH
```

* Set JAVA_HOME to JDK21 required for building netty:
```shell
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-s390x
export PATH=$JAVA_HOME/bin:$PATH
java -version
```

* Build netty 4.1.119:
```shell
cd $SOURCE_ROOT
git clone -b netty-4.1.119.Final https://github.com/netty/netty.git
cd netty
curl -fsSL -o netty.patch "${PATCH_URL}/netty.patch"
patch -p1 < netty.patch
rm -rf netty.patch
mvn clean install -DskipTests -Dmaven.test.skip=true
```

* Download Bazel 9.3.3 distribution archive:
```shell
cd $SOURCE_ROOT
wget https://github.com/bazelbuild/bazel/releases/download/9.3.3/bazel-9.3.3-dist.zip
mkdir -p dist/bazel && cd dist/bazel
unzip -q ../../bazel-9.3.3-dist.zip
chmod -R +w .
curl -sSL "${PATCH_URL}/protobuf.patch" | git apply --ignore-whitespace -
```

* Build the bootstrap bazel:
```shell
cd ${SOURCE_ROOT}/dist/bazel
bash ./compile.sh
```

* Checkout the Bazel 9.3.3 source code and apply the patch:
```shell
cd $SOURCE_ROOT
git clone --depth 1 -b 9.3.3 https://github.com/bazelbuild/bazel.git
cd bazel
curl -sSLO $PATCH_URL/bazel.patch
patch -p1 < bazel.patch
rm -f bazel.patch
```

* Copy the netty and netty-tcnative jar into the respective bazel directory:
```bash
cp $SOURCE_ROOT/netty-tcnative/openssl-classes/target/netty-tcnative-classes-2.0.70.Final.jar \
    $SOURCE_ROOT/netty-tcnative/boringssl-static/target/netty-tcnative-boringssl-static-2.0.70.Final-linux-s390_64.jar \
    $SOURCE_ROOT/netty/buffer/target/netty-buffer-4.1.119.Final.jar \
    $SOURCE_ROOT/netty/codec/target/netty-codec-4.1.119.Final.jar \
    $SOURCE_ROOT/netty/codec-http/target/netty-codec-http-4.1.119.Final.jar \
    $SOURCE_ROOT/netty/codec-http2/target/netty-codec-http2-4.1.119.Final.jar \
    $SOURCE_ROOT/netty/common/target/netty-common-4.1.119.Final.jar \
    $SOURCE_ROOT/netty/handler/target/netty-handler-4.1.119.Final.jar \
    $SOURCE_ROOT/netty/handler-proxy/target/netty-handler-proxy-4.1.119.Final.jar \
    $SOURCE_ROOT/netty/resolver/target/netty-resolver-4.1.119.Final.jar \
    $SOURCE_ROOT/netty/resolver-dns/target/netty-resolver-dns-4.1.119.Final.jar \
    $SOURCE_ROOT/netty/transport/target/netty-transport-4.1.119.Final.jar \
    $SOURCE_ROOT/netty/transport-classes-epoll/target/netty-transport-classes-epoll-4.1.119.Final.jar \
    $SOURCE_ROOT/netty/transport-classes-kqueue/target/netty-transport-classes-kqueue-4.1.119.Final.jar \
    $SOURCE_ROOT/netty/transport-native-unix-common/target/netty-transport-native-unix-common-4.1.119.Final-linux-s390_64.jar \
    $SOURCE_ROOT/netty/transport-native-kqueue/target/netty-transport-native-kqueue-4.1.119.Final.jar \
    $SOURCE_ROOT/netty/transport-native-epoll/target/netty-transport-native-epoll-4.1.119.Final-linux-s390_64.jar \
    $SOURCE_ROOT/bazel/third_party
```

* Build Bazel:
```shell
cd $SOURCE_ROOT/bazel
${SOURCE_ROOT}/dist/bazel/output/bazel build //src:bazel --compilation_mode=opt --stamp --embed_label=9.3.3
mkdir -p output
cp bazel-bin/src/bazel output/bazel
```

* Bazel version:
```shell
export PATH=$SOURCE_ROOT/bazel/output:$PATH
bazel --version
bazel 9.3.3
```

## 2. Execute Test Suite (Optional)

* Run complete test suite:
```shell

sudo localedef -i en_US -f ISO-8859-1 en_US.ISO-8859-1 

cd $SOURCE_ROOT/bazel

# The patches change repositories.bzl, so refresh MODULE.bazel.lock; otherwise --lockfile_mode=error skips ~300 targets at analysis
./output/bazel mod deps --lockfile_mode=update "${DOWNLOADER_FLAGS[@]}"
./output/bazel test --compilation_mode=opt --lockfile_mode=error --build_tests_only --flaky_test_attempts=3 --test_timeout=3600 --local_test_jobs=4 --jobs=8 -- //scripts/... //src/java_tools/... //src/main/starlark/tests/builtins_bzl/... //src/test/... //src/tools/execlog/... //src/tools/one_version/... //src/tools/singlejar/... //src/tools/workspacelog/... //third_party/ijar/... //tools/aquery_differ/... //tools/python/... //tools/bash/... //tools/test/... -//scripts/packages/...
```
* Run individual test:
```shell
cd $SOURCE_ROOT/bazel
./output/bazel test --compilation_mode=opt --lockfile_mode=error --build_tests_only --flaky_test_attempts=3 --test_timeout=3600 -- //<module_name>:<testcase_name>
```
  For example:
```shell
cd $SOURCE_ROOT/bazel
./output/bazel test --compilation_mode=opt --lockfile_mode=error --build_tests_only --flaky_test_attempts=3 --test_timeout=3600 -- //src/test/cpp/util:md5_test
```
_**Notes:**_

_1. The following test would be skipped, since prebuilt `ijar` and `singlejar` binaries haven't been released for s390x:_
* `//src/test/shell/bazel:bazel_java_test_defaults_prebuilt`
  
_2. The following test would fail unless IPv6 is enabled on the system:_
* `//src/test/java/com/google/devtools/build/lib/bazel/bzlmod:BzlmodTests`

_3. More information on running Bazel in a low memory environment:_
* [https://bazel.build/advanced/performance/memory](https://bazel.build/advanced/performance/memory)

## References:
   - https://bazel.build/
   - https://bazel.build/start
   - https://bazel.build/install/compile-source
   - https://bazel.build/external/overview#bzlmod
   - https://bazel.build/advanced/performance/memory
