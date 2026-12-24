# Building HAProxy

Below versions of HAProxy are available in respective distributions at the time of creation of these build instructions:

*   RHEL 8.10 has `1.8.27`
*   RHEL (9.6, 9.8) have `2.8.14`
*   RHEL (10.0, 10.2) have `3.0.5`
*   SLES 15 SP7 has `2.8.11`
*   Ubuntu 22.04 has `2.4.30`
*   Ubuntu 24.04 has `2.8.30`

The instructions provided below specify the steps to build [HAProxy](https://www.haproxy.org/) version 3.5.1 on Linux on IBM Z for following distributions:
*   RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
*   SLES (15 SP7, 16)
*   Ubuntu (22.04, 24.04)

_**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build and Install HAProxy

### 1.1. Build using script

If you want to build haproxy using manual steps, go to STEP 1.2

Use the following commands to build HAProxy using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/HAProxy). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/HAProxy/3.5.1/build_haproxy.sh

# Build HAProxy
bash build_haproxy.sh [Provide -t option for executing build with tests]
```
If the build completes successfully, go to STEP 2. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.


### 1.2. Install the build dependencies
```bash
export SOURCE_ROOT=/<source_root>/
export PATCH_URL=https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/HAProxy/3.5.1/patch
```

*   RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
    ```bash
    sudo yum install -y gcc gcc-c++ git gzip make tar wget xz zlib-devel lua-devel patch pcre2 pcre2-devel systemd-devel openssl-devel diffutils perl
    ```

*   SLES 15 SP7
    ```bash
    sudo zypper install -y awk findutils gcc gcc-c++ git gzip make tar wget xz zlib-devel libopenssl-devel lua54-devel patch pcre2-devel systemd-devel
    ```

*   SLES 16
    ```bash
    sudo zypper install -y awk diffutils findutils gcc gcc-c++ git gzip make tar wget xz libopenssl-devel lua54-devel patch pcre2-devel systemd-devel
    ```

*   Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get update
    sudo apt-get install -y gcc g++ git gzip make tar wget curl xz-utils zlib1g-dev liblua5.4-dev patch libpcre2-dev libsystemd-dev libssl-dev
    ```

### 1.3. Install additional dependencies

* Lua 5.4.0 (RHEL 8.x)
    ```bash
    cd $SOURCE_ROOT
    wget https://www.lua.org/ftp/lua-5.4.0.tar.gz
    tar xzvf lua-5.4.0.tar.gz
    cd lua-5.4.0
    sed -i '61 i \\t$(CC) -shared -ldl -Wl,-soname,liblua$R.so -o liblua$R.so $? -lm $(MYLDFLAGS)\n' src/Makefile
    make clean
    make linux "MYCFLAGS=-fPIC" "R=5.4"
    sudo make install
    sudo cp /usr/local/bin/lua* /usr/bin/
    sudo cp src/liblua5.4.so /usr/lib64/
    sudo rm -f /usr/lib64/liblua.so
    sudo ln -s /usr/lib64/liblua5.4.so /usr/lib64/liblua.so

    lua -v
    ```

_**Note:** All supported RHEL distributions use the distro-provided OpenSSL installed through the `openssl-devel` package._

### 1.4. Download HAProxy source package

```bash
cd $SOURCE_ROOT
wget https://www.haproxy.org/download/3.5/src/haproxy-3.5.1.tar.gz
tar xzvf haproxy-3.5.1.tar.gz
cd haproxy-3.5.1

# Apply s390x fix
curl -fsSL -o haproxy_s390x.patch ${PATCH_URL}/haproxy_s390x.patch
patch -p1 < haproxy_s390x.patch
```

### 1.5. Build and Install HAProxy

```bash
make all TARGET=linux-glibc USE_PCRE2=1 USE_PCRE2_JIT=1 USE_LUA=1 USE_OPENSSL=1
sudo make install
sudo ln -sf /usr/local/sbin/haproxy /usr/sbin/
```
_**Note:** For more advanced build options, please visit the installation [documentation](https://github.com/haproxy/haproxy/blob/master/INSTALL) for HAProxy._

```bash
haproxy -v
```

## 2. Testing - Regression Tests (optional)

### 2.1. Install distro packages needed for running the tests.

*   RHEL 8.10
    ```bash
    sudo yum install -y socat curl openssl python38
    ```

*   RHEL (9.6, 10.0)
    ```bash
    sudo yum install -y curl socat python3 openssl
    ```
    _**Note:**_ _Add the `--allowerasing` option to the `yum` command above if any dependency conflicts are encountered._

*   RHEL (9.8, 10.2)
    ```bash
    sudo yum install -y curl socat python3 crypto-policies-scripts openssl
    ```
    _**Note:**_ _Add the `--allowerasing` option to the `yum` command above if any dependency conflicts are encountered._

*   SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y ninja socat python3 curl openssl
    ```

*   Ubuntu 22.04
    ```bash
    sudo apt-get update
    sudo apt-get install -y ninja-build socat curl openssl python3
    ```

*   Ubuntu 24.04
    ```bash
    sudo apt-get update
    sudo apt-get install -y tzdata ninja-build socat curl python3 openssl
    ```

### 2.2. Run regression tests.
```bash
cd $SOURCE_ROOT
cd haproxy-3.5.1

scripts/build-vtest.sh

make -C addons/wurfl/dummy

make -j$(nproc) all \
      ERR=1 \
      TARGET=linux-glibc \
      CC=gcc \
      DEBUG="-DDEBUG_STRICT -DDEBUG_MEMORY_POOLS -DDEBUG_POOL_INTEGRITY" \
      USE_PCRE2=1 USE_PCRE2_JIT=1 USE_LUA=1 USE_OPENSSL=1 USE_WURFL=1 WURFL_INC=addons/wurfl/dummy WURFL_LIB=addons/wurfl/dummy USE_DEVICEATLAS=1 DEVICEATLAS_SRC=addons/deviceatlas/dummy USE_PROMEX=1 USE_51DEGREES=1 51DEGREES_SRC=addons/51degrees/dummy/pattern \
      ADDLIB="-Wl,-rpath,/usr/local/lib/ -Wl,-rpath,$HOME/opt/lib/"

sudo make install
```

* For RHEL (9.x, 10.x)
```bash
ORIGINAL_CRYPTO_POLICY="$(update-crypto-policies --show)"
sudo update-crypto-policies --set LEGACY

ulimit -n 65536
export VTEST_TIMEOUT="${VTEST_TIMEOUT:-60}"

make reg-tests VTEST_PROGRAM=../vtest/vtest REGTESTS_TYPES=default,bug,devel
TEST_RC=$?

sudo update-crypto-policies --set "$ORIGINAL_CRYPTO_POLICY"
test "$TEST_RC" -eq 0
```

* For other supported distributions
```bash
ulimit -n 65536
export VTEST_TIMEOUT="${VTEST_TIMEOUT:-60}"
make reg-tests VTEST_PROGRAM=../vtest/vtest REGTESTS_TYPES=default,bug,devel
```

## References:
- [HAProxy.org](http://www.haproxy.org/)
