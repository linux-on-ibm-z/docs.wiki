
# Building libc6-compat

Below version of [libc6-compat (musl-libc)](http://musl.libc.org/) is available in respective distributions at the time of creation of these build instructions:
* Ubuntu 22.04 has `1.2.2`
* Ubuntu 24.04 has `1.2.4`

The instructions provided below specify the steps to build [libc6-compat](http://musl.libc.org/) version 1.2.6 on Linux on IBM Z for the following distributions:

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
* SLES (15 SP7, 16)
* Ubuntu (22.04, 24.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

## 1. Build using script

If you want to build libc6-compat using manual steps, go to Step 2.

Use the following commands to build libc6-compat using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/libc6-compat). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/libc6-compat/1.2.6/build_libc6compat.sh
# Build libc6-compat
bash build_libc6compat.sh
```

In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## 2. Install the Dependencies

 ```bash
export SOURCE_ROOT=/<source_root>/
  ```

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)

 ```bash
 sudo yum install -y gcc gcc-c++ make wget tar
 ```

* SLES (15 SP7, 16)
 ```bash
 sudo zypper install -y gcc gcc-c++ make wget tar bzip2 zlib-devel gzip
 ```

* Ubuntu (22.04, 24.04)
```bash
sudo apt-get update
sudo apt-get install -y gcc g++ tar wget make cmake bzip2 zlib1g-dev g++-multilib
```

## 3. Build and Install libc6-compat
* Download source code
  ```bash
  cd $SOURCE_ROOT
  wget https://musl.libc.org/releases/musl-1.2.6.tar.gz
  tar -xzf musl-1.2.6.tar.gz
  ```

* Build and Install libc6-compat
  ```bash
  cd $SOURCE_ROOT/musl-1.2.6
  ./configure
  make
  sudo make install
  ```

## References:
 * https://pkgs.alpinelinux.org/package/edge/main/s390x/musl
 * http://musl.libc.org/
 * http://git.musl-libc.org/cgit/musl/tree/INSTALL
 