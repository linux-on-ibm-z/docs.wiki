# Building Beats

The instructions provided below specify the steps to build [Beats](https://www.elastic.co/products/beats) version 9.6.0 on Linux on IBM Z for the following distributions:

- RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
- SLES 15 SP7
- Ubuntu (22.04, 24.04)

_**General Notes:**_

- _When following the steps below please use a standard permission user unless otherwise specified._

- _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build using script

If you want to build Beats using manual steps, go to STEP 2.

Use the following commands to build Beats using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Beats). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Beats/9.6.0/build_beats.sh

# Build Beats
bash build_beats.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 4. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## 2. Install the Dependencies

```bash
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Beats/9.6.0/patch"
```

- RHEL (8.10, 9.6, 9.8, 10.0, 10.2)

  ```bash
  sudo yum install -y git curl make wget tar gcc gcc-c++ libpcap-devel openssl openssl-devel which acl zlib-devel patch systemd-devel libjpeg-devel python3-devel bzip2-devel gdbm-devel libdb-devel libffi-devel libuuid-devel ncurses-devel readline-devel sqlite-devel tk-devel xz xz-devel iproute
  ```

- SLES 15 SP7

  ```bash
  sudo zypper install -y git curl gawk make wget tar gcc gcc-c++ libpcap libpcap-devel acl patch libsystemd0 systemd-devel libjpeg62-devel openssl libopenssl-devel zlib-devel gzip gdbm-devel libbz2-devel libdb-4_8-devel libffi-devel libnsl-devel libuuid-devel ncurses-devel readline-devel sqlite3-devel tk xz-devel timezone iproute2
  ```

- Ubuntu (22.04, 24.04)

  ```bash
  sudo apt-get update
  sudo DEBIAN_FRONTEND=noninteractive apt-get install -y git curl make wget tar gcc g++ libcap-dev libpcap0.8-dev openssl libssh-dev acl rsync tzdata patch fdclone libsystemd-dev libjpeg-dev libffi-dev libbz2-dev libdb-dev libgdbm-dev liblzma-dev libncurses-dev libreadline-dev libsqlite3-dev libssl-dev tk-dev uuid-dev xz-utils zlib1g-dev iproute2
  ```

### 2.1. Install and configure Python

- Install `Python 3.13.17`

  Beats 9.6.0 requires Python 3.13.17 (`.python-version`) for running tests. Install `Python 3.13.17` using the following script:

  ```
  cd $SOURCE_ROOT
  wget -q https://www.python.org/ftp/python/3.13.17/Python-3.13.17.tgz
  tar -xzf Python-3.13.17.tgz
  cd Python-3.13.17
  ./configure --prefix=/opt/python3.13 --enable-optimizations --with-lto
  make -j$(nproc)
  sudo make install
  export PATH=/opt/python3.13/bin:$PATH
  ```

- Install `rustc`

  ```bash
  cd $SOURCE_ROOT
  wget -O rustup-init.sh https://sh.rustup.rs
  bash rustup-init.sh -y
  export PATH=$PATH:$HOME/.cargo/bin
  ```


### 2.2. Install `Go`

```bash
cd $SOURCE_ROOT
wget -q https://go.dev/dl/go1.27.4.linux-s390x.tar.gz
chmod ugo+r go1.27.4.linux-s390x.tar.gz
sudo mkdir -p /usr/local/go-1.27.4
sudo tar -C /usr/local/go-1.27.4 --strip-components=1 -xzf go1.27.4.linux-s390x.tar.gz
export GOROOT=/usr/local/go-1.27.4
export PATH=$GOROOT/bin:$PATH
sudo update-alternatives --install /usr/bin/s390x-linux-gnu-gcc s390x-linux-gnu-gcc /usr/bin/gcc 10   # For RHEL & SLES
go version
```

### 2.3. Set default permissions

```bash
export GOPATH=$(go env GOPATH)
mkdir -p $GOPATH
export PATH=$GOPATH/bin:$PATH
```

The default permissions of files in the `GOPATH` directory should not have write access for `group` or `others`. Check default permissions using the below commands

```bash
cd $GOPATH
touch test && ls -la test && rm test
```

If `group` or `others` have write access to this test file, then we have to change the default permissions using ACL.

```bash
sudo setfacl -dm u::rwx,g::r,o::r $GOPATH
cd $GOPATH
touch test && ls -la test && rm test
```

If you get an error like `setfacl: Operation not supported`. ACL might be disabled on your filesystem. To enable ACL refer the below links:

<https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/system_administrators_guide/ch-access_control_lists> (RHEL)  
<https://documentation.suse.com/sles/15-SP7/html/SLES-all/cha-security-acls.html> (SLES)
<https://help.ubuntu.com/community/FilePermissionsACLs> (Ubuntu) 

Please note that ACL cannot be enabled or modified from NFS client.

## 3. Build and Test Beats

### 3.1. Download `Beats` Source, Dependencies and Apply the Patch

```bash
export GRPC_PYTHON_BUILD_SYSTEM_OPENSSL=true
export PYTHON_EXE=python3.13
mkdir -p $GOPATH/src/github.com/elastic
cd $GOPATH/src/github.com/elastic
git clone -b v9.6.0 https://github.com/elastic/beats.git
```

The Beats binaries themselves build without any source patch. The two patches below only change tests and are needed only if you run the test suites in STEP 3.2. Apply them once, before running the tests:

```bash
cd $GOPATH/src/github.com/elastic/beats
curl -sSLO ${PATCH_URL}/auditbeat-ebpf-skip.patch
git apply auditbeat-ebpf-skip.patch
curl -sSLO ${PATCH_URL}/heartbeat-tls-cipher.patch
git apply heartbeat-tls-cipher.patch
```

- `auditbeat-ebpf-skip.patch` skips the auditbeat `file_integrity` `*__ebpf` system tests on architectures where the eBPF reader is not built (it is built only for amd64 and arm64).
- `heartbeat-tls-cipher.patch` relaxes the expected `tls.cipher` in the heartbeat test helper on s390x when the CPU has no AES-GCM hardware support (CPACF). Go then negotiates ChaCha20-Poly1305 instead of AES-GCM. On s390x with CPACF the exact cipher is still checked.

### 3.2. Compile, test and generate configuration files for `Beats`

Currently Beats available for linux are: filebeat, packetbeat, metricbeat, heartbeat and auditbeat.

#### 3.2.1. To compile, test and generate configuration files for a particular Beat use the commands as shown below

- For `filebeat`, `packetbeat` and `heartbeat`

```bash
cd $GOPATH/src/github.com/elastic/beats/<beat_name>
make
make update
make fmt
make unit
make system-tests
cp -r build/kibana .      # For filebeat and packetbeat only
```

- For `auditbeat`

```bash
cd $GOPATH/src/github.com/elastic/beats/auditbeat
go mod tidy
make
make update
make fmt
```

  Upstream `tk-btf` does not support s390x, so the `auditbeat` kprobes unit tests fail with `unsupported architecture`. Build `tk-btf` with the s390x patch and point `auditbeat` at it. The version must match the `tk-btf` version in `beats/go.mod` (`v0.3.0` for Beats 9.6.0), otherwise the `replace` is ignored.

```bash
export TK_BTF_VERSION=v0.3.0
cd $GOPATH/src/github.com/elastic
git clone -b ${TK_BTF_VERSION} https://github.com/elastic/tk-btf.git
cd tk-btf
curl -sSLO ${PATCH_URL}/tk-btf.patch
git apply tk-btf.patch
go generate ./...
cd $GOPATH/src/github.com/elastic/beats/auditbeat
go mod edit -replace=github.com/elastic/tk-btf@${TK_BTF_VERSION}=$GOPATH/src/github.com/elastic/tk-btf
go mod tidy
make unit
make test
cp -r build/kibana .
```

- For `metricbeat`

```bash
cd $GOPATH/src/github.com/elastic/beats/metricbeat
go install github.com/magefile/mage@latest
mage build
mage update
mage fmt
mage unitTest
cp -r build/kibana .
```

For example, for `Packetbeat`:

```bash
cd $GOPATH/src/github.com/elastic/beats/packetbeat
make
make update
make fmt
make unit
make system-tests
cp -r build/kibana .
```

_**Notes:**_

- We are skipping integration-test as it uses dockerfiles and docker images specific to x86.
- Below tests are failing on s390x and x86 _`github.com/elastic/beats/v7/filebeat/input/journald`_ 

## 4. To start individual Beats (Optional)

Please refer to [Get started with the Beats](https://www.elastic.co/beats) for basic validation test.

## References:

- <https://www.elastic.co/guide/en/beats/devguide/current/beats-contributing.html>
- <https://www.elastic.co/docs/reference/beats>
