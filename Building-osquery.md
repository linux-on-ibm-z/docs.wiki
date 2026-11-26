# Building osquery

The instructions provided below specify the steps to build [osquery](https://github.com/osquery/osquery) version 5.24.1 on Linux on IBM Z for the following distributions:

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
* SLES (15 SP7, 16)
* Ubuntu (22.04, 24.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
* _Docker is required for building the osquery-toolchain._

Note: osquery (5.24.1) was verified with docker version 29.4.1 at the time of creation of these instructions.

## 1. Build using script

If you want to build osquery using manual steps, go to STEP 2.

Use the following commands to build osquery using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/osquery). Please make sure `wget` is installed.

```shell
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/osquery/5.24.1/build_osquery.sh

# Build osquery
bash build_osquery.sh [Provide -t option for executing build with tests]
```

If the build and tests complete successfully, go to STEP 7. In case of error, check the `<source_root>/logs/` directory for more details or go to STEP 2 to follow the manual build steps.

## 2. Set environment variables

```bash
export SOURCE_ROOT=/<source_root>/
export TOOLCHAIN_BUILD=$SOURCE_ROOT/toolchain-build
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/osquery/5.24.1/patch"
```

## 3. Install Dependencies

### 3.1 Install Basic Dependencies

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)

    The `help2man`, `ninja-build`, `python3-wheel` and `texinfo` packages are provided by the CodeReady Builder repository, so enable it first:

    ```bash
    sudo yum install -y yum-utils
    sudo yum-config-manager --enable codeready-builder-for-rhel-$(source /etc/os-release && echo ${VERSION_ID%%.*})-s390x-rpms
    ```

    ```bash
    sudo yum install -y git python3 python3-pip python3-setuptools python3-psutil python3-six python3-wheel python3-devel \
    gcc-c++ gcc automake autoconf gettext bison flex unzip help2man libtool ncurses-devel make ninja-build curl \
    patch texinfo gawk wget xz bzip2 cmake pkgconfig ca-certificates file perl rpm binutils
    ```

* SLES (15 SP7)

    ```bash
    sudo zypper install -y git-core python3 python3-pip python3-setuptools python3-psutil python3-six python3-wheel python3-devel \
    gcc-c++ gcc automake autoconf gettext-tools bison flex unzip help2man libtool ncurses-devel make ninja curl \
    patch texinfo gawk wget xz bzip2 cmake pkg-config ca-certificates file perl rpm binutils tar gzip
    ```

* SLES (16)

    SLES 16 does not ship a `texinfo` package, `makeinfo` provides the same tooling, and `pkg-config` is provided by `pkgconf-pkg-config`. The Python packages are installed into a virtual environment in the next step, so they are not needed here.

    ```bash
    sudo zypper install -y git-core python3 python3-devel \
    gcc-c++ gcc automake autoconf gettext-tools bison flex unzip help2man libtool ncurses-devel make ninja curl \
    patch makeinfo gawk wget xz bzip2 cmake pkgconf-pkg-config ca-certificates file perl rpm binutils tar gzip
    ```

* Ubuntu (22.04, 24.04)

    ```bash
    sudo apt-get update
    sudo DEBIAN_FRONTEND=noninteractive apt-get install -y git python3 python3-pip python3-venv python3-setuptools python3-psutil \
    python3-six python3-wheel g++ gcc automake autoconf gettext bison flex unzip help2man libtool-bin libncurses-dev \
    make ninja-build patch texinfo gawk wget xz-utils bzip2 cmake pkg-config ca-certificates file perl rpm binutils curl
    ```

### 3.2. Install required Python packages

* For SLES 16 and Ubuntu 24.04:

    ```bash
	python3 -m venv $SOURCE_ROOT/osquery-venv
	source $SOURCE_ROOT/osquery-venv/bin/activate

	python3 -m pip install psutil timeout_decorator thrift==0.11.0 osquery pexpect==3.3 docker
    ```

* For RHEL, SLES 15 SP7 and Ubuntu 22.04:

    ```bash
    python3 -m pip install --user timeout_decorator thrift==0.11.0 osquery pexpect==3.3 docker "requests>=2.26"
    ```

## 4. Build the osquery toolchain using Docker

* The osquery-toolchain is built inside a Docker container to ensure a consistent build environment.

### 4.1. Build toolchain in Docker container

```bash
cd $SOURCE_ROOT
docker run --privileged=true -i --name osquery-toolchain-build ubuntu:22.04 bash -c \
"apt-get update; \
DEBIAN_FRONTEND=noninteractive apt-get install -y sudo vim git python3 python3-pip python3-setuptools python3-psutil \
python3-six python3-wheel g++ gcc automake autoconf gettext bison flex unzip help2man libtool-bin libncurses-dev \
make ninja-build patch texinfo gawk wget xz-utils bzip2 cmake pkg-config ca-certificates file perl rpm binutils curl; \
useradd -m test || true; \
usermod -aG sudo test; \
chown -R test:test /home/test; \
cd /home/test; \
git clone -b 1.3.0 https://github.com/osquery/osquery-toolchain.git; \
cd osquery-toolchain;
curl -sSL $PATCH_URL/toolchain_ubuntu.patch | git apply -
bash -n build.sh; 
sudo -u test bash -c 'cd /home/test/osquery-toolchain; ./build.sh /home/test/toolchain-build;'; \
cd /home/test/toolchain-build/final; \
mv sysroot osquery-toolchain; \
tar -pcvJf osquery-toolchain-1.3.0.tar.xz osquery-toolchain;
"
```

### 4.2. Extract osquery-toolchain tar.xz from container

```bash
cd $SOURCE_ROOT
docker cp osquery-toolchain-build:/home/test/toolchain-build/final/osquery-toolchain-1.3.0.tar.xz .
mkdir -p $TOOLCHAIN_BUILD
tar -xJvf osquery-toolchain-1.3.0.tar.xz -C $TOOLCHAIN_BUILD
docker rm -f osquery-toolchain-build
```

### 4.3. Verification of osquery-toolchain

```bash
export OSQUERY_TOOLCHAIN_SYSROOT="$TOOLCHAIN_BUILD/osquery-toolchain"
$OSQUERY_TOOLCHAIN_SYSROOT/usr/bin/clang --version
```

The output should display the clang version information from the toolchain.

## 5. Configure and build osquery

### 5.1. Clone the osquery repository

```bash
cd $SOURCE_ROOT
git clone -b 5.24.1 https://github.com/osquery/osquery.git
cd osquery
git submodule update --init --recursive
```

### 5.2. Apply patches

* Apply all required patches for osquery:

    ```bash
    curl -sSL ${PATCH_URL}/osquery_generated.patch | git apply -
    curl -sSL ${PATCH_URL}/osquery_main.patch | git apply -
    curl -sSL ${PATCH_URL}/ebpf_common.patch | git apply -
    curl -sSL ${PATCH_URL}/ebpfpub.patch | git apply -
    curl -sSL ${PATCH_URL}/rocksdb.patch | git apply -
    curl -sSL ${PATCH_URL}/s2n.patch | git apply -
    curl -sSL ${PATCH_URL}/test_cases.patch | git apply -
    ```

* RHEL only:

    ```bash
    curl -sSL ${PATCH_URL}/linux_test_case_rhel.patch | git apply -
    ```

### 5.3. Build osquery

Create the build directory and compile osquery:

```bash
mkdir -p build
cd build
cmake -DOSQUERY_TOOLCHAIN_SYSROOT="$OSQUERY_TOOLCHAIN_SYSROOT" -DOSQUERY_BUILD_TESTS=ON ..
cmake --build . -j1
```

## 6. Testing (Optional)

### 6.1. Run the functional verification test suites

```bash
cd $SOURCE_ROOT/osquery/build
ctest --output-on-failure -j1
```

### 6.2. To run individual tests

```bash
cd $SOURCE_ROOT/osquery/build
ctest --output-on-failure -R tools_tests_testfschangestable
```

**Note:** 
- The test case `tools_tests_testfschangestable` requires Docker to be installed and running.

_**Known limitation:** The BPF-based tables `bpf_process_events` and `bpf_socket_events` are registered but return no rows on s390x. osquery's vendored `ebpfpub` uses the deprecated BPF helper `bpf_probe_read`, which the kernel provides only on architectures that select `ARCH_HAS_NON_OVERLAPPING_ADDRESS_SPACE` (x86_64 and aarch64). s390x does not, so the `clone` probe is rejected by the kernel verifier and the BPF event publisher does not start. This is not reported when querying the tables; it is only visible in the `osqueryd` log when running with `--disable_events=false --enable_bpf_events=true`. The Audit-based `process_events` and `socket_events` tables are unaffected and remain the supported path. Upstream has deprecated the BPF tables and plans to remove them in osquery 6.0.0, see [process-auditing.md](https://github.com/osquery/osquery/blob/5.24.1/docs/wiki/deployment/process-auditing.md) and [osquery#8691](https://github.com/osquery/osquery/issues/8691)._

## 7. Verification (Optional)

### 7.1. Verify osquery installation

```bash
cd $SOURCE_ROOT/osquery/build
./osquery/osqueryi --version
```

Expected output:
```bash
osqueryi version 5.24.1
```

### 7.2. Start osquery interactive shell

```bash
cd $SOURCE_ROOT/osquery/build
./osquery/osqueryi
```

### 7.3. Example queries

Run these SQL queries in osquery shell:

```sql
-- Get OS version
SELECT * FROM os_version;

-- List running processes
SELECT pid, name, path FROM processes LIMIT 10;

-- Check system uptime
SELECT * FROM uptime;
```

## 8. References:

- [osquery repository](https://github.com/osquery/osquery)
- [osquery-toolchain repository](https://github.com/osquery/osquery-toolchain)
- [osquery documentation](https://osquery.readthedocs.io/)
