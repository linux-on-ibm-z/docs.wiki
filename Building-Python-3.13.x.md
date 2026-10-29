# Building Python 3.13.x

Below versions of Python are available in respective distributions at the time of creation of these build instructions:
* RHEL 8.10 has `3.12.12`
* RHEL (9.6, 9.8) have `3.13.18`
* RHEL (10.0, 10.2) have `3.12.12`
* SLES (15 SP7, 16) have `3.13.18`
* Ubuntu 22.04 has `3.10.6`
* Ubuntu 24.04 has `3.12.3`

The instructions provided below specify the steps to build [Python](https://www.python.org/) version 3.13.18 on Linux on IBM Z for following distributions:
* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
* SLES (15 SP7, 16)
* Ubuntu (22.04, 24.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build and Install Python 3.13.x


### 1.1. Build using script

   If you want to build Python using manual steps, go to STEP 1.2.

   Use the following commands to build Python using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Python3). Please make sure you have wget installed.

   ```shell
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Python3/3.13.18/build_python3.sh

   # Build Python
   bash build_python3.sh  [Provide -t option for executing build with tests] 
   ```

If the build completes successfully, go to STEP 1.6. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.
### 1.2. Install dependencies
```bash
export SOURCE_ROOT=/<source_root>/
```

*   RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
    ```bash
    sudo yum install -y bzip2-devel gcc gcc-c++ gdbm-devel libdb-devel libffi-devel libuuid-devel make ncurses-devel openssl-devel tar tk-devel wget xz zlib-devel diffutils xz-devel patch
    ```

*   SLES (15 SP7, 16)
    ```bash
    sudo zypper ref -s
    sudo zypper install -y gawk gcc gcc-c++ gdbm-devel libbz2-devel libffi-devel libopenssl-devel libuuid-devel make ncurses-devel tar tk-devel wget xz-devel zlib-devel gzip libtirpc-devel
    ```


*   Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get update
    sudo DEBIAN_FRONTEND=noninteractive apt-get install -y gcc g++ libbz2-dev libdb-dev libffi-dev libgdbm-dev liblzma-dev libncurses-dev libreadline-dev libsqlite3-dev libssl-dev make tar tk-dev uuid-dev wget xz-utils zlib1g-dev patch
    ```

### 1.3. Download source code
```bash
cd $SOURCE_ROOT
wget https://www.python.org/ftp/python/3.13.18/Python-3.13.18.tgz
tar -xzf Python-3.13.18.tgz
```

### 1.4. Configure the build
Skipping the prefix will result in installing Python in default location `/usr/local`.
```bash
cd $SOURCE_ROOT/Python-3.13.18
./configure --prefix=<build-location>
```
For instance,
```bash
cd $SOURCE_ROOT/Python-3.13.18
./configure --prefix=/usr/local
```

### 1.5. Build the source and install the binaries
```bash
cd $SOURCE_ROOT/Python-3.13.18
make
sudo make install
```

### 1.6. Verify Python3 version
```
python3 -V
```
The output should be:
```bash
Python 3.13.18
```
## 2. Testing (Optional)
### 2.1. Run the functional verification test suites
```bash
cd $SOURCE_ROOT/Python-3.13.18
```
Run the test suites
```bash
sudo make test
```

### 2.2. Make verbose test suite
```bash
cd $SOURCE_ROOT/Python-3.13.18
sudo make test TESTOPTS="-v test_<suite_name>"
```
For instance,
```bash
cd $SOURCE_ROOT/Python-3.13.18
sudo make test TESTOPTS="-v test_pty"
```

_**Note:** Following python test case has been observed to fail intermittently. It should pass on rerun._

* `test_pty` 

## References:
- [Release notes for Python 3.13.18](https://www.python.org/downloads/release/python-31318/)
- https://github.com/python/cpython#testing
- https://www.python.org
