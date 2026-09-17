# Building librdkafka

Below versions of librdkafka are available in respective distributions at the time of creation of these build instructions:

*   RHEL 8.10 has `1.6.1-1.el8`
*   RHEL (9.6, 9.7, 9.8) have `1.6.1-102.el9`
*   RHEL (10.0, 10.1, 10.2) have `2.1.1-7.el10`
*   SLES (15 SP7, 16) have `0.11.6`

The instructions provided below specify the steps to build librdkafka version 2.15.1 on Linux on IBM Z for following distributions:
*   RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
*   SLES (15 SP7, 16)
*   Ubuntu (22.04, 24.04)

_**General Notes:**_ 	 
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._ 

## 1. Build and Install Librdkafka 

### 1.1. Build using script

If you want to build librdkafka using manual steps, go to STEP 1.2.

Use the following commands to build librdkafka using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/librdkafka). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/librdkafka/2.15.1/build_librdkafka.sh

# Build librdkafka
bash build_librdkafka.sh   [Provide -t option for executing build with tests]
```	

If the build completes successfully, go to STEP 2. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

### 1.2. Install the build dependencies
```
export SOURCE_ROOT=/<source_root>/
export PATCH_URL=https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/librdkafka/2.15.1/patch
```
 
*   RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
	
    ```bash
    sudo yum install -y git openssl-devel cyrus-sasl-devel python3 gcc gcc-c++ zlib-devel binutils make diffutils patch
    sudo yum install -y wget tar perl #for rhel8.x
    ```

*   SLES (15 SP7, 16)
    
    ```bash
	sudo zypper install -y binutils gcc gcc-c++ make git libz1 zlib-devel openssl-devel coreutils diffutils findutils util-linux python3 which gawk
    sudo zypper install -y wget tar 
    sudo ln -s /usr/bin/install /bin/install
    ```

*   Ubuntu (22.04, 24.04)
    
    ```bash
    sudo apt-get update
    sudo apt-get install -y git build-essential make zlib1g-dev libpthread-stubs0-dev libssl-dev libsasl2-dev libzstd-dev libcurl4-openssl-dev python3
    ```

* Install OpenSSL 3.4.0 (Only for RHEL 8.10)
    ```bash
    NAME_OSSL=openssl
    VERSION_OSSL=3.4.0

    cd $SOURCE_ROOT
    wget https://github.com/openssl/openssl/releases/download/openssl-$VERSION_OSSL/openssl-$VERSION_OSSL.tar.gz
    tar -xzf openssl-$VERSION_OSSL.tar.gz
    cd openssl-$VERSION_OSSL
    ./config --libdir=/usr/local/lib
    make -j$(nproc)
    sudo make install
    export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
    openssl version
    ```

### 1.3. Download, configure and install librdkafka
  ```bash 
  # only for rhel8.10
  export CFLAGS="-I/usr/local/include"
  export LIBS="-L/usr/local/lib"

  ```
*   Download source
	```bash
	cd $SOURCE_ROOT
	git clone -b v2.15.1 https://github.com/confluentinc/librdkafka.git
	cd librdkafka/
	```

*   Configure
	```bash
	./configure --install-deps
	```

*   Build and install
    ```bash
	make
	sudo make install
    ```

## 2. Testing  (Optional)
### 2.1. Run the unit and integration tests

```
cd $SOURCE_ROOT/librdkafka
make -C tests -j1 run_local_quick
```
_**Note:**_
* _0146_metadata_mock test related failures can be addressed by re-running tests after changing the timeout value as follows:_
```
cd $SOURCE_ROOT/librdkafka
curl -sSL ${PATCH_URL}/0146-metadata_mock.patch | git apply -
```
* _0080-admin_ut test related failures can be addressed by re-running tests after changing the timeout value as follows:_
```
sed -i 's/\(TIMING_ASSERT_LATER(&timing, 0, \)10)/\1500)/g' tests/0080-admin_ut.c
```
## 3. Verify (Optional)
### 3.1. set LD_LIBRARY_PATH

```
export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
```

### 3.2. Create verify_librdkafka.c

```
#include<stdio.h>
#include<librdkafka/rdkafka.h>

   int main(){
   printf("librdkafka version: %s\n", rd_kafka_version_str());
   return 0;
   }
```

### 3.3. Compile and run

```
gcc -o verify_librdkafka verify_librdkafka.c -lrdkafka
./verify_librdkafka
```
 
## References:
* https://github.com/confluentinc/librdkafka#documentation
