# Building SaltStack

Below versions of SaltStack(Salt) are available in respective distributions at the time of creation of these build instructions:  
*   RHEL (9.6, 9.8) have `3005.4`
*   SLES 16 has `3006.0`
*   Ubuntu 22.04 has `3004.1`

The instructions provided below specify the steps to build [SaltStack(Salt)](https://docs.saltproject.io/en/latest/contents.html) version 3008.2 on Linux on IBM Z for the following distributions:
*   RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
*   SLES (15 SP7, 16)
*   Ubuntu (22.04, 24.04)
           
_**General notes:**_ 

*   _When following the steps below please use a standard permission user unless otherwise specified._  
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build using script

If you want to build Salt using manual steps, go to STEP 2.

Use the following commands to build Salt using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/SaltStack). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/SaltStack/3008.2/build_salt.sh

# Build Salt
bash build_salt.sh   [Provide -t for executing build with tests]
```

If the build completes successfully, go to STEP 5 to configure salt. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## 2. Install the dependencies
```
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/SaltStack/3008.2/patch/"
```

_**Note**:_ _RHEL (all versions) enable the EPEL and CodeReady Builder repositories first (set `RHEL_MAJOR` to the major release, i.e. `8`, `9` or `10`)._
```bash
export RHEL_MAJOR=8 \
sudo yum install -y "https://dl.fedoraproject.org/pub/epel/epel-release-latest-${RHEL_MAJOR}.noarch.rpm" \
sudo yum config-manager --set-enabled "codeready-builder-for-rhel-${RHEL_MAJOR}-s390x-rpms"
```
    
*   RHEL (8.10)
    ```
    sudo yum install -y procps-ng zeromq-devel cyrus-sasl-devel gcc gcc-c++ git libffi-devel libtool libxml2-devel libxslt-devel make man swig tar wget cmake bzip2-devel gdbm-devel libdb-devel libnsl2-devel libuuid-devel ncurses-devel openssl openssl-devel readline-devel sqlite-devel tk-devel xz xz-devel zlib-devel glibc-langpack-en diffutils cargo file iproute
    ```

*   RHEL (9.6, 9.8)
    ```
    sudo yum install -y procps-ng zeromq-devel cyrus-sasl-devel gcc gcc-c++ git rust cargo libffi-devel libtool libxml2-devel libxslt-devel make man openssl-devel swig tar wget cmake python3-devel python3-pip bzip2-devel sqlite-devel file iproute
    ```

*   RHEL (10.0, 10.2)
    ```
    sudo yum install -y procps-ng zeromq-devel cyrus-sasl-devel gcc gcc-c++ git rust cargo libffi-devel libtool libxml2-devel libxslt-devel make man openssl-devel tar wget cmake python3-devel python3-pip bzip2-devel sqlite-devel file iproute autoconf automake
    ```
        
*   SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y curl cyrus-sasl-devel gawk gcc gcc-c++ git openssh-clients systemd python3-devel python3-pip libopenssl-devel libxml2-devel libxslt-devel make man tar wget cmake libnghttp2-devel gdbm-devel libbz2-devel libdb-4_8-devel libffi-devel libuuid-devel ncurses-devel readline-devel sqlite3-devel tk-devel xz-devel zlib-devel gzip bzip2 cargo
    ```

*   Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get update
    sudo apt-get install -y wget g++ gcc git libffi-dev libsasl2-dev libssl-dev libxml2-dev libxslt1-dev make man tar libz-dev pkg-config apt-utils curl cmake libbz2-dev libdb-dev libgdbm-dev liblzma-dev libncurses-dev libreadline-dev libsqlite3-dev tk-dev uuid-dev xz-utils zlib1g-dev file iproute2 autoconf automake libtool
    ```

### 2.1 Install Python and required dependencies
* Install `Python 3.10.18` 
    ```
    cd $SOURCE_ROOT
    wget https://www.python.org/ftp/python/3.10.18/Python-3.10.18.tgz
    tar -xzf Python-3.10.18.tgz
    cd Python-3.10.18
    ./configure --prefix=/usr/local --exec-prefix=/usr/local --enable-loadable-sqlite-extensions
    make
    sudo make install
    export PATH=/usr/local/bin:$PATH
    sudo mkdir -p /usr/bin
    sudo ln -sf /usr/local/bin/python3.10 /usr/bin/python3
    python3 -V
    ```
    
* Install Rust 1.100.1 using `rustup` (skip the `curl` command if `rustup` is already installed)
    ```
    curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --profile minimal
    export PATH="$HOME/.cargo/bin:$PATH"
    rustup install 1.100.1
    rustup default 1.100.1
    ```

* Install M2Crypto (RHEL only)
   *   RHEL (8.10)
    ```
    pip3 install "M2Crypto<0.40"
    ```

*   RHEL (9.6, 9.8)
    ```
    pip3 install M2Crypto
    ```
    _**Note**: M2Crypto is skipped on RHEL 10+ (swig unavailable); Salt uses cryptography instead._
    
* Install libzmq and pyzmq (SLES and Ubuntu only)
    ```bash
    wget https://github.com/zeromq/libzmq/releases/download/v4.3.5/zeromq-4.3.5.tar.gz
    tar -xzf zeromq-4.3.5.tar.gz
    cd zeromq-4.3.5
    ./configure
    make
    sudo make install
    sudo ldconfig
    pip3 install pyzmq
    ```

* Install Libgit2
    ```bash
    cd $SOURCE_ROOT
    wget https://github.com/libgit2/libgit2/archive/refs/tags/v1.9.0.tar.gz
    tar xzf v1.9.0.tar.gz
    cd libgit2-1.9.0/
    cmake .
    make
    sudo make install
    ```
* Install OPENSSL3 (RHEL 8.10 only)
    ```bash
    sudo yum install -y openssl3 openssl3-devel
    export OPENSSL_INCLUDE_DIR=/usr/include/openssl3
    export OPENSSL_LIB_DIR=/usr/lib64/openssl3
    export OPENSSL_NO_VENDOR=1
    export LD_LIBRARY_PATH=/usr/lib64/openssl3:/usr/lib64:${LD_LIBRARY_PATH:-}
    ```

* Install Python packages-
    ```bash
    python3 -m pip install setuptools wheel && python3 -m pip wheel cassandra-driver==3.28.0 websocket-client==0.40.0 --no-build-isolation
	python3 -m pip install pyzmq PyYAML cryptography==49.0.0 msgpack jinja2 psutil tornado python-dateutil genshi looseversion packaging distro  
    ```

## 3. Build and install
### Clone the repository and install SaltStack
```bash
cd $SOURCE_ROOT
git clone --depth 1 -b v3008.2 https://github.com/saltstack/salt.git
cd salt
curl -sSL $PATCH_URL/salt.patch |  git apply -
sed -i 's/mercurial==7.2.2/mercurial==7.2.6/' requirements/static/ci/py3.10/linux.lock
sed -i '/^lxml==/c\lxml==5.2.1' requirements/static/ci/py3.10/linux.lock
find requirements/static -name '*.lock' -exec sed -i 's/^protobuf==.*/protobuf==5.29.5/' {} +
find requirements/static -name '*.lock' -exec sed -i 's/^pyzmq==27.1.0/pyzmq==27.2.0/' {} +
echo 'protobuf>=5.29,<6' >> requirements/base.txt
pip3 install -e .
```
_**Note (RHEL 8.10):**_ _pin `cryptography` and `pyopenssl` in the pkg lock files and cap them in `requirements/base.txt`,
since newer versions require OpenSSL 3.0+ and RHEL 8 ships OpenSSL 1.1._

```bash
find requirements/static/pkg -name '*.lock' -exec sed -i 's/^cryptography==.*/cryptography==42.0.8/' {} + \
find requirements/static/pkg -name '*.lock' -exec sed -i 's/^pyopenssl==.*/pyopenssl==24.2.1/' {} + \
sed -i 's/cryptography>=48.0.0; python_version >= .3.10./cryptography>=42.0.8,<43.0.0; python_version >= "3.10"/' requirements/base.txt \
sed -i 's/pyopenssl>=26.2.0/pyopenssl>=24.2.1,<26.0.0/' requirements/base.txt \
pip3 install -e .
```

## 4. Test SaltStack (Optional)
_See [Salt upstream testing guide](https://docs.saltproject.io/en/3008/topics/development/tests/index.html) for details._
  ```bash
  cd $SOURCE_ROOT/salt
  sudo mkdir -p /var/log/salt /etc/salt/pki/minion /var/cache/salt/minion /var/run/salt /srv/salt
  sudo chown -R $(whoami) /var/log/salt /etc/salt /var/cache/salt /var/run/salt /srv/salt
  export SALT_FD_LEAK_TOLERANCE=20
  pip3 install nox
  python3 -m nox -e "test-3(coverage=False)" --install-only
  for NOX_VENV in $(find .nox -maxdepth 1 -name 'test-*' -type d); do
      if [ -f "$NOX_VENV/bin/activate" ]; then
          source "$NOX_VENV/bin/activate"
          pip install -e .
          deactivate
      fi
  done
  python3 -m nox -e "test-3(coverage=False)" --reuse-existing-virtualenvs -- --core-tests -o "asyncio_mode=auto"
  ```

   _**Note**: *A small number of flaky test failures may be observed (test\_get\_log\_level\_cli, test\_jid\_in\_ret\_event, test\_chaos\_partition\_and\_heal). These are upstream test-ordering or timing issues and pass on individual rerun.*_

   _**Note (RHEL 10)**: *RHEL 10's default crypto-policy disables SHA1 signatures. Salt's upstream code defaults to SHA1 for minion-master authentication, so some SHA1-specific tests will be skipped on RHEL 10. Users can set `export OPENSSL_ENABLE_SHA1_SIGNATURES=1` to re-enable SHA1 if needed.*_

## 5. Configure SaltStack to run self-contained version
*   Edit `$SOURCE_ROOT/salt/master` and `$SOURCE_ROOT/salt/minion`:
 ```bash
 currentuser="$(whoami)"
 sed -i "s/#user: root/user: $currentuser/" conf/master
 sed -i 's,#root_dir: /,'"root_dir: $SOURCE_ROOT"',' conf/master
 sed -i 's/#publish_port: 4505/publish_port: 4505/' conf/master
 sed -i 's/#ret_port: 4506/ret_port: 4506/' conf/master
 sed -i 's/#master: salt/master: localhost/' conf/minion
 sed -i "s/#user: root/user: $currentuser/" conf/minion
 sed -i 's,#root_dir: /,'"root_dir: $SOURCE_ROOT"',' conf/minion
 sed -i 's/#master_port: 4506/master_port: 4506/' conf/minion
 sed -i 's/#id:/id: saltdev/' conf/minion
 ```
   _**Note**: *If the ret_port value in the master config file is changed, set the same value to master_port value in the minion config file*_

*   Now you can start your Salt master and minion, specifying the config dir.:
    ```bash
    salt-master --config-dir=$SOURCE_ROOT/salt/conf --log-level=debug --daemon
    salt-minion --config-dir=$SOURCE_ROOT/salt/conf --log-level=debug --daemon
    ```
   _**Note**: *If above command throws error `salt-master: command not found` then set PATH as `export PATH=$SOURCE_ROOT/.local/bin:$PATH`*_
     *install -y salt-master salt-minion salt-ssh salt-syndic salt-cloud salt-api*
     
*   Now you should be able to accept the minion key:
    ```bash
    salt-key -c $SOURCE_ROOT/salt/conf -Ay
    ```
*   Check that your master/minion are communicating:
    ```bash
    salt -c $SOURCE_ROOT/salt/conf \* test.version
    ```

### References: 
- [https://docs.saltproject.io/salt/user-guide/en/latest/topics/overview.html](https://docs.saltproject.io/salt/user-guide/en/latest/topics/overview.html)  
- [https://docs.saltstack.com/en/latest/topics/development/hacking.html](https://docs.saltstack.com/en/latest/topics/development/hacking.html)  
