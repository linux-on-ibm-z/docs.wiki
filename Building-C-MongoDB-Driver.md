# Building MongoDB C Driver

Below versions of MongoDB C Driver are available in respective distributions at the time of creation of these build instructions:

*	RHEL (8.10, 9.6, 9.8) have `1.30.17`
*	RHEL (10.0, 10.2) have `2.5.10`
*	Ubuntu 22.04 has `1.21.0`
*	Ubuntu 24.04 has `1.26.0`


_**Note:**_ _The instructions provided below specify the steps to build [MongoDB C Driver](https://mongoc.org/) version 2.6.1 on Linux on IBM Z for following distributions:_
*	Ubuntu (22.04, 24.04)
*	RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
*	SLES (15 SP7, 16)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
MongoDB C Driver can be installed with Package Manager as mentioned [here](https://www.mongodb.com/docs/languages/c/c-driver/current/libmongoc/ref/packages/#package-installation-reference)
## 1. Install MongoDB C Driver
### 1.1. Install dependencies
  ```
  export SOURCE_ROOT=/<source_root>/
  ``` 
* Ubuntu (22.04, 24.04)
  ```
  sudo apt-get update
  sudo apt-get install -y cmake gcc libsasl2-dev libssl-dev make pkg-config tar wget curl
  ```

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
  ```
  sudo yum install -y cmake gcc openssl-devel cyrus-sasl-devel make pkg-config tar wget curl diffutils
  ```
  _**Note:**_ _Add the `--allowerasing` option to the `yum` command above if any dependency conflicts are encountered._

* SLES 15 SP7
  ```
  sudo zypper install -y cmake cyrus-sasl-devel gcc-c++ make libopenssl-devel pkg-config snappy-devel tar wget gzip
  ```

* SLES 16
  ```
  sudo zypper install -y cmake cyrus-sasl-devel gcc-c++ make libopenssl-devel pkgconf-pkg-config snappy-devel tar wget gzip
  ```

### 1.2. Configure, build and install the MongoDB C Driver
```shell
cd $SOURCE_ROOT
wget https://github.com/mongodb/mongo-c-driver/archive/refs/tags/2.6.1.tar.gz
tar -xzf 2.6.1.tar.gz
cd mongo-c-driver-2.6.1
mkdir cmake-build
cd cmake-build
cmake -D BUILD_VERSION="2.6.1" ..
make
sudo make install
sudo ldconfig
#Required before compiling and running sample application
# For RHEL and SLES
export LD_LIBRARY_PATH=/usr/local/lib64 
export PKG_CONFIG_PATH=/usr/local/lib64/pkgconfig

```
## 2. Verification (Optional)
Refer to the official MongoDB C Driver Getting Started guide [here](https://www.mongodb.com/docs/languages/c/c-driver/current/get-started/#starting-mongodb)

## References:
* [MongoDB C Driver](http://mongoc.org/)
* [MongoDB C Driver Installation](https://www.mongodb.com/docs/languages/c/c-driver/current/)
