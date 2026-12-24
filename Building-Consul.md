# Building Consul

The following version of Consul are available in the respective distribution at the time of creation of these build instructions:

* Ubuntu 22.04 has `1.8.7`


The instructions provided below specify the steps to build [Consul](https://www.consul.io/) version 2.1.1 on Linux on IBM Z for following distributions:

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
* SLES (15 SP7, 16)
* Ubuntu (22.04, 24.04)

***General Notes:***

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build and Install Consul

#### 1.1. Build using script

   If you want to build consul using manual steps, go to STEP 1.2.

   Use the following commands to build consul using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Consul). Please make sure you have wget installed.

   ```bash
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Consul/2.1.1/build_consul.sh

   # Build consul
   bash build_consul.sh   [Provide -t option for executing build with tests]
   ```

If the build completes successfully, go to STEP 3. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2. Install dependencies

  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)

  ```bash
  sudo yum install -y curl gcc git make wget diffutils procps-ng tar python3 python3-pip unzip
  ```

* SLES (15 SP7, 16)

  ```bash
  sudo zypper install -y curl gzip libnghttp2-devel which gcc git-core make wget awk unzip tar python3 python3-pip
  ```

* Ubuntu (22.04, 24.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y curl gcc git make wget unzip  tar libc6-dev tzdata
  ```

* Add user binary path(Only for RHEL and SLES)
  ```bash
  export PATH="${SOURCE_ROOT}/.local/bin:${PATH}"
  ```

* Install Go version `1.26.11`

  ```bash
  cd $SOURCE_ROOT
  export GO_VERSION="1.26.11"
  export INSTALL_DIR="${SOURCE_ROOT}/${GO_VERSION}"
  export GOROOT=${INSTALL_DIR}
  sudo mkdir -p "${INSTALL_DIR}"
  wget -q  https://go.dev/dl/go"$GO_VERSION".linux-s390x.tar.gz
  chmod ugo+r go"$GO_VERSION".linux-s390x.tar.gz
  sudo tar -C "${INSTALL_DIR}" --strip-components=1 -xzf go"$GO_VERSION".linux-s390x.tar.gz
  export PATH="$GOROOT/bin:$PATH"
  sudo update-alternatives --install /usr/bin/s390x-linux-gnu-gcc s390x-linux-gnu-gcc /usr/bin/gcc 100 # (Only on RHEL and SLES)
  go version
  ```

#### 1.3. Get the source code and build Consul

```bash
export GOPATH=$SOURCE_ROOT
mkdir -p $GOPATH/src/github.com/hashicorp
cd $GOPATH/src/github.com/hashicorp

git clone -b v2.1.1 --depth 1 https://github.com/hashicorp/consul.git
cd consul
make tools
make dev
export PATH="$GOPATH/bin/:$PATH"
```

#### 1.4. Verifying the installation

```bash
consul -v
```

You will get a similar output to this:

```bash

Consul v2.1.1
Revision 294ca16
Build Date 2026-11-30T11:31:51Z
Protocol 2 spoken by default, understands 2 to 3 (agent will automatically use protocol >2 when speaking to compatible agents)
```

## 2. Testing (Optional)

#### 2.1. Run test cases

```bash
cd $GOPATH/src/github.com/hashicorp/consul/
sed -i "s/timeout: 10m/timeout: 2h/1" .golangci.yml
sed -i "s/  go test -v/  go test -v -timeout=2h/1" Makefile
make test
```
The `make test` command will run the tests.

_**Notes:**_
  * _If you encounter a failure in `TestTakeReturn` under `github.com/hashicorp/consul/sdk/freeport`, changing ulimit to a larger number could make the test pass. For example:_
  ```bash
  ulimit -n 2048
  ```
  * _If you encounter a failure in `TestDebugCommand` under `github.com/hashicorp/consul/command/debug`, setting umask value to 0022 could make the test pass. For example:_
  ```bash
  umask 0022
  ```
  * _Some tests might fail. Re-run these tests individually and they should pass. In case of unexpected test failures, try running the test individually using command:_
  ```bash
  go test -v <package_name> -run <failed_test_name>
  ```
   _For example: `TestHealthServiceNodes_NodeMetaFilter`_
  ```bash
  go test -v github.com/hashicorp/consul/agent -run TestHealthServiceNodes_NodeMetaFilter 
  ```
  * _On SLES 16 minimal images `uptime` is not installed (it is in the `coreutils-systemd` package), so `TestExecCommand`, `TestExecCommand_CrossDC`, `TestExecCommand_NoShell` and `TestHandleRemoteExec` fail. Install it before running the tests:_
  ```bash
  sudo zypper install -y coreutils-systemd
  ```
  * _`TestAPI_OperatorRaftLeaderTransfer` (api), `TestAgent_Monitor` (agent) and `TestAPI_ClientTLSOptions` (api) have been seen to fail intermittently on both s390x and x86_64, so a single re-run may not pass._

## 3. Verification (Optional)
To start a Consul cluster,  please refer to Getting Started guide [here](https://www.consul.io/intro/getting-started/join.html). [Start Consul server](https://developer.hashicorp.com/consul/tutorials/get-started-vms/virtual-machine-gs-deploy#start-consul-server)

## References:

- [Consul Source Code](https://github.com/hashicorp/consul)
- [Consul Website](https://www.consul.io/)
- [Consul Getting Started](https://learn.hashicorp.com/consul/?track=getting-started#getting-started)
