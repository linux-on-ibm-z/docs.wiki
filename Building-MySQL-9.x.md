# Building MySQL 9.x
Below versions of MySQL are available in respective distributions at the time creation of these build instructions:
*   RHEL (8.10, 9.6, 9.8) have `8.0.46`
*   RHEL (10.0, 10.2) have `8.4.13`
*   Ubuntu (22.04, 24.04) has `8.0.46`

The instructions provided below specify the steps to build [MySQL](https://dev.mysql.com/) version 9.7.4 on Linux on IBM Z for the following distributions:
*   RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
*   SLES (15 SP7, 16)
*   Ubuntu (22.04, 24.04)
 
### _**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### 1. Build using script
If you want to build MySQL using manual steps, go to Step 2.
Use the following commands to build MySQL using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/MySQL). Please make sure you have wget installed.
```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/MySQL/9.7.4/build_mysql.sh

# Build MySQL
bash build_mysql.sh   [Provide -t option for executing build with tests]
```
If the build completes successfully, go to STEP 4. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### 2. Install dependencies
```
export SOURCE_ROOT=/<source_root>/
export MYSQL_INSTALL="${SOURCE_ROOT}/mysql-install"
export PATCH_URL=https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/MySQL/9.7.4/patch
```
#### 2.1. Install required dependencies 
*   RHEL 8.10
    ```bash 
    sudo yum install -y curl libcurl-devel wget bison bzip2 gcc gcc-c++ git hostname ncurses-devel openssl openssl-devel pkgconfig tar procps wget zlib-devel doxygen cmake diffutils rpcgen make libtirpc-devel libarchive net-tools libudev-devel gcc-toolset-14-gcc gcc-toolset-14-gcc-c++ gcc-toolset-14-binutils gcc-toolset-14-annobin-plugin-gcc cpan perl-JSON perl-Memoize psmisc zip mecab-ipadic
    sudo PERL_MM_USE_DEFAULT=1 cpan Expect
    sudo yum install -y xz 
    source /opt/rh/gcc-toolset-14/enable
    ```
*   RHEL (9.6, 9.8)
    ```bash
    sudo yum install -y libcurl-devel
    sudo yum install -y wget bison bzip2 bzip2-devel gcc gcc-c++ git xz xz-devel hostname ncurses ncurses-devel openssl procps openssl-devel pkgconfig tar wget zlib-devel doxygen cmake diffutils rpcgen make libtirpc-devel libarchive tk-devel gdb gdbm-devel sqlite-devel readline-devel libdb-devel libffi-devel libuuid-devel libnsl2-devel net-tools libudev-devel gcc-toolset-14-gcc gcc-toolset-14-gcc-c++ gcc-toolset-14-binutils gcc-toolset-14-annobin-plugin-gcc cpan perl-JSON perl-Memoize psmisc zip mecab-ipadic
    sudo yum install -y protobuf-c-compiler protobuf-compiler protobuf-lite protobuf-c-devel protobuf-devel protobuf-lite-devel
    sudo PERL_MM_USE_DEFAULT=1 cpan Expect
    source /opt/rh/gcc-toolset-14/enable
    ```
* RHEL (10.0, 10.2)
  ```bash 
    sudo yum install -y libcurl-devel
    sudo yum install -y wget bison bzip2 bzip2-devel gcc gcc-c++ git xz xz-devel hostname ncurses ncurses-devel openssl procps openssl-devel pkgconfig tar wget zlib-devel doxygen cmake diffutils rpcgen make libtirpc-devel libarchive tk-devel gdb gdbm-devel sqlite-devel readline-devel libdb-devel libffi-devel libuuid-devel libnsl2-devel net-tools libudev-devel cpan perl-JSON perl-Memoize psmisc zip mecab-ipadic 
    sudo yum install -y protobuf-c-compiler protobuf-compiler protobuf-lite protobuf-c-devel protobuf-devel protobuf-lite-devel 
    sudo dnf install -y perl-Expect perl-IO-Tty || \
    sudo env PERL_MM_USE_DEFAULT=1 cpan -T Expect

    perl -MExpect -e 'print "Expect version: $Expect::VERSION\n"'
    perl -MIO::Pty -e 'print "IO::Pty module is available\n"'
    ```
* SLES 15 SP7
    ```bash
    sudo zypper install -y curl libcurl-devel make cmake bison gcc14 gcc14-c++ git-core hostname ncurses-devel openssl procps openssl-devel pkg-config gawk doxygen libtirpc-devel rpcgen tar wget net-tools-deprecated xz timezone gzip unzip perl-JSON perl-Expect libudev-devel
    sudo update-alternatives --install /usr/bin/cc cc /usr/bin/gcc-14 14
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-14 14
    sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-14 14
    sudo update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++-14 14
    sudo ln -sf /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc
    sudo ln -sf /usr/bin/cpp-14 /usr/bin/cpp
    ```
* SLES 16
    ```bash
    sudo zypper install -y curl libcurl-devel make cmake bison gcc15 gcc15-c++ git-core hostname ncurses-devel openssl procps libopenssl-devel pkgconf-pkg-config gawk doxygen libtirpc-devel rpcgen tar wget net-tools xz timezone gzip unzip perl-JSON perl-Expect systemd-devel patch diffutils which
    sudo update-alternatives --install /usr/bin/cc cc /usr/bin/gcc-15 15
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-15 15
    sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-15 15
    sudo update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++-15 15
    sudo ln -sf /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc
    sudo ln -sf /usr/bin/cpp-15 /usr/bin/cpp
    ```
*   Ubuntu 22.04
    ```bash
    sudo apt-get update
    sudo DEBIAN_FRONTEND=noninteractive apt-get install -y curl dpkg-dev wget tar bison cmake gcc g++ git hostname libncurses-dev libssl-dev make openssl pkg-config gawk procps doxygen python-is-python3 net-tools libtirpc-dev libarchive-tools xz-utils libjson-perl libexpect-perl mecab-ipadic-utf8 psmisc zip libcurl4-openssl-dev libudev-dev
    sudo apt-get install -y libprotoc-dev libprotobuf-c-dev libprotobuf-dev protobuf-c-compiler protobuf-compiler
    ```
*   Ubuntu 24.04
    ```bash
    sudo apt-get update
    sudo DEBIAN_FRONTEND=noninteractive apt-get install -y curl dpkg-dev wget tar bison cmake gcc g++ git hostname libncurses-dev libssl-dev make openssl pkg-config gawk procps doxygen python-is-python3 net-tools libtirpc-dev libarchive-tools xz-utils libjson-perl libexpect-perl mecab-ipadic-utf8 psmisc zip libcurl4-openssl-dev libudev-dev
    sudo apt-get install -y libprotoc-dev libprotobuf-c-dev libprotobuf-dev protobuf-c-compiler protobuf-compiler
    ```

### 3. Build, install and test
#### 3.1. Download MySQL source code
```bash
cd $SOURCE_ROOT
git clone -b mysql-9.7.4 --depth 1 https://github.com/mysql/mysql-server.git
cd "$SOURCE_ROOT/mysql-server"
curl -sSL "${PATCH_URL}/mt-asm.patch" | git apply -
curl -sSL "${PATCH_URL}/NdbHW.patch" | git apply -
curl -sSL "${PATCH_URL}/router-test.patch" | git apply -
curl -sSL "${PATCH_URL}/ut0rnd.patch" | git apply -
curl -sSL "${PATCH_URL}/type-vector.patch" | git apply -
curl -sSL "${PATCH_URL}/loaddata.patch" | git apply -

rm -rf build "$MYSQL_INSTALL"
mkdir -p build "$MYSQL_INSTALL"

mkdir build
cd build
```  
#### 3.2. Configure, build and install MySQL
```bash
# For RHEL 8.x, RHEL 10.x and SLES (15 SP7, 16) Only
cd "$SOURCE_ROOT/mysql-server/build"

cmake .. \
  -DWITH_SSL=system \
  -DCMAKE_INSTALL_PREFIX="$MYSQL_INSTALL"

# For RHEL 9.x, Ubuntu Only
cd "$SOURCE_ROOT/mysql-server/build"

cmake .. \
  -DWITH_SSL=system \
  -DWITH_PROTOBUF=system \
  -DCMAKE_INSTALL_PREFIX="$MYSQL_INSTALL"

# For RHEL 10.x
make -j2
# For all distros
make -j $(nproc)

make install

# Verify the installation
test -x "$MYSQL_INSTALL/bin/mysqld"
"$MYSQL_INSTALL/bin/mysqld" --version

test -x "$MYSQL_INSTALL/mysql-test/mysql-test-run.pl"
```
_**Note:**_ Do not use `sudo make install` for this build-and-test workflow. Installing as the current user under `$MYSQL_INSTALL` ensures that the same user owns the binaries, plugins, and test files.
_**Note:**_ For more MySQL source configuration options, please visit their official [guide](https://dev.mysql.com/doc/refman/9.7/en/source-configuration-options.html).

#### 3.3. Run unit tests (Optional)
* Use the below commands to run the unit test suite:
  ```bash
  cd $SOURCE_ROOT/mysql-server/build

  # For RHEL 8.x, RHEL 10.x and SLES (15 SP7, 16) Only
  export LD_PRELOAD="$SOURCE_ROOT/mysql-server/build/library_output_directory/libprotobuf-lite.so.24.4.0${LD_PRELOAD:+:${LD_PRELOAD}}"   # To fix routertest test failures

  # For all distros
  make test
  ```
* Use the below command to run an individual test case (for example `routertest_component_routing_splicer`):
  ```bash
  ctest -VV -R routertest_component_routing_splicer
  ```
#### 3.4. Run integration tests (Optional)
* Use the below commands to run the integration test suite:
  ```bash
  rm -rf "$SOURCE_ROOT/mysql-test/var"
  mkdir -p "$SOURCE_ROOT/mysql-test/var/tmp"
  cd "$MYSQL_INSTALL/mysql-test"
  # Skip main.file_contents because it validates the standard MySQL
  # installation layout, which does not match the custom
  # CMAKE_INSTALL_PREFIX used by this build.
  ./mysql-test-run.pl \
    --vardir="$SOURCE_ROOT/mysql-test/var" \
    --tmpdir="$SOURCE_ROOT/mysql-test/var/tmp" \
    --suite=main \
    --force \
    --skip-test=file_contents 
  ```
* Use the below commands to run an individual test case (for example `main.slow_log`):
  ```bash
  rm -rf "$SOURCE_ROOT/mysql-test/slow-log-var"
  mkdir -p "$SOURCE_ROOT/mysql-test/slow-log-var/tmp"

  cd "$MYSQL_INSTALL/mysql-test"

  ./mysql-test-run.pl main.slow_log \
    --vardir="$SOURCE_ROOT/mysql-test/slow-log-var" \
    --tmpdir="$SOURCE_ROOT/mysql-test/slow-log-var/tmp" \
    --retry=0
  ```
_**Note:**_
  * _Below test cases might fail if IPv6 is not enabled:_
    * NdbGetInAddr-t
    * _routertest_harness_net_ts_internet_
    * _routertest_component_http_server_

### 4. Post installation setup and testing (Optional)
Refer to this [guide](https://dev.mysql.com/doc/refman/9.7/en/postinstallation.html) for the Postinstallation Setup and Testing overview.

## References:
- <https://dev.mysql.com/doc/refman/9.7/en/> - MySQL 9.7 Reference Manual
- <https://dev.mysql.com/doc/refman/9.7/en/source-installation.html> - Installing MySQL from Source
