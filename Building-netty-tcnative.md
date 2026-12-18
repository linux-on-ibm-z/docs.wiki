
# Building netty-tcnative

Below versions of netty-tcnative are available in respective distributions at the time of creation of these build instructions:
*    SLES 15 SP7 has `2.0.84`


The instructions provided below specify the steps to build [netty-tcnative](https://netty.io/wiki/forked-tomcat-native.html) version 2.0.87 on Linux on IBM Z for following distributions:

*    RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
*    SLES (15 SP7, 16)
*    Ubuntu (22.04, 24.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

### 1. Build using script

If you want to build netty-tcnative using manual steps, go to STEP 2.

Use the following commands to build netty-tcnative using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/netty-tcnative). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/netty-tcnative/2.0.87/build_netty.sh

# Build netty-tcnative
bash build_netty.sh

# Show supported Java options and usage
bash build_netty.sh -h
```

If the build completes successfully, go to STEP 6. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### 2. Install dependencies
```shell
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/netty-tcnative/2.0.87/patch"
```

On RHEL, enable CodeReady Builder and the EPEL repository for your RHEL major version and s390x architecture before installing dependencies. `patchelf` is provided by EPEL; `libstdc++-static` requires CodeReady Builder.

* RHEL (8.10, 10.0, 10.2)
    ```shell
    sudo yum install -y ninja-build cmake perl gcc gcc-c++ libarchive openssl-devel apr-devel autoconf automake libtool make tar git wget golang curl libstdc++-static.s390x xz-devel gzip python3-devel patch patchelf diffutils
    ```

* RHEL (9.6, 9.8)
    ```shell
    sudo yum install -y ninja-build cmake perl gcc gcc-c++ libarchive openssl-devel apr-devel autoconf automake libtool make tar git wget golang libstdc++-static.s390x xz-devel gzip python3-devel patch patchelf diffutils
    ```

* SLES (15 SP7, 16)
    ```shell
    sudo zypper install -y gawk ninja cmake perl libopenssl-devel apr-devel autoconf automake libtool make tar git wget gcc gcc-c++ gzip maven go curl xz python3 patch which diffutils
    ```

* Ubuntu (22.04, 24.04)
    ```shell
    sudo apt-get update
    sudo apt-get install -y ninja-build cmake patch perl golang libssl-dev libapr1-dev autoconf automake libtool make tar git wget curl libtool-bin xz-utils gzip python3 patchelf
    ```
#### 2.1 Install `patchelf` from source (SLES only)

```shell
cd /tmp
wget https://github.com/NixOS/patchelf/releases/download/0.14.5/patchelf-0.14.5.tar.gz
tar -xzf patchelf-0.14.5.tar.gz
cd patchelf-0.14.5
./configure --prefix=/usr/local
make -j2
sudo make install
cd $SOURCE_ROOT
```
#### 2.2 Build `libffi` library (For AdoptOpenJDK8 hotspot on Ubuntu, SLES and RHEL 9.x, 10.x)

```shell
cd $SOURCE_ROOT/
wget ftp://sourceware.org/pub/libffi/libffi-3.2.1.tar.gz
tar xvfz libffi-3.2.1.tar.gz
cd libffi-3.2.1
./configure --prefix=/usr/local
make
sudo make install
sudo ldconfig
sudo ldconfig /usr/local/lib64
``` 
#### 2.3 Install Java

* With IBM Semeru Runtime
    * Download and install IBM Semeru Runtime (Java 8, 11 or 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
		
* With Eclipse Adoptium Temurin Runtime
	* Download and install Eclipse Adoptium Temurin Runtime (Java 11 or 17) from [here](https://adoptium.net/temurin/releases/).
   
* Download and install AdoptOpenJDK HotSpot (Java 8) from [here](https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/download/jdk8u292-b10/OpenJDK8U-jdk_s390x_linux_hotspot_8u292b10.tar.gz) .

  For this archived Java 8 build, also set the heap limit used by the script:
  ```shell
  export JAVA_TOOL_OPTIONS='-Xmx2048M'
  ```

* With OpenJDK 17
  * RHEL (8.10, 9.6, 9.8)
    ```bash
    sudo yum install -y java-17-openjdk java-17-openjdk-devel
    ```

  * SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y java-17-openjdk-devel
    ```

  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-17-jdk
    ```

* With OpenJDK 11
  * RHEL (8.10, 9.6, 9.8)
    ```bash
    sudo yum install -y java-11-openjdk-devel
    ```

  * SLES 15 SP7
    ```bash
    sudo zypper install -y java-11-openjdk-devel
    ```
 
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-11-jdk
    ```
    
* With OpenJDK 8
  * RHEL (8.10, 9.6, 9.8)
    ```bash
    sudo yum install -y java-1.8.0-openjdk-devel.s390x
    ```

  * SLES 15 SP7
    ```bash
    sudo zypper install -y java-1_8_0-openjdk-devel
    ```
 
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-8-jre openjdk-8-jdk

    ```
### 3. Set JAVA_HOME

```shell
 export JAVA_HOME=/<path to java>/
 export PATH=$JAVA_HOME/bin:$PATH
```

_**Note:** At the time of creation of these build instructions, netty-tcnative was verified with Eclipse Adoptium Temurin Runtime (Java 11 build 11.0.33.1+1, Java 17 build 17.0.21.1+2), IBM Semeru Runtime Open Edition (Java 8 build 8.0.512.0, Java 11 build 11.0.33.0, Java 17 build 17.0.21.0), OpenJDK Runtime Environment (AdoptOpenJDK Java 8)(build 1.8.0_292-b10), OpenJDK 8, 11 and 17._

### 4. Download source code
```shell
 cd $SOURCE_ROOT
 git clone -b netty-tcnative-parent-2.0.87.Final https://github.com/netty/netty-tcnative.git
 cd netty-tcnative
```

### 5. Build netty-tcnative
```shell
 cd $SOURCE_ROOT/netty-tcnative
 # Use the s390x-supported BoringSSL source and guard SSL_CREDENTIAL APIs missing from it.
 wget -O boringssl-s390x.patch "${PATCH_URL}/boringssl-s390x.patch"
 patch -p1 < $SOURCE_ROOT/netty-tcnative/boringssl-s390x.patch
```

 * Build netty-tcnative
 ```shell
 ./mvnw install -DmuslCheck.skip=true
```

### 6. Set LD_LIBRARY_PATH
```shell
export LD_LIBRARY_PATH=$SOURCE_ROOT/netty-tcnative/openssl-dynamic/target/native-build/.libs/:$LD_LIBRARY_PATH
```

### References:
- http://netty.io/wiki/forked-tomcat-native.html
- https://github.com/netty/netty-tcnative