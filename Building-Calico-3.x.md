# Building Calico

The instructions specify the steps to build [Calico](https://www.tigera.io/project-calico/) version v3.32.2 on Linux on IBM Z for following distributions:

- RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
- SLES 15 SP7
- Ubuntu (22.04, 24.04)

### **_General Notes:_**

- _When following the steps below please use a standard permission user unless otherwise specified._
- _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
- _Please note that in case if any calico module build gets failed, make sure to run `make clean` before rerunning the build command._

### Prerequisites

* Docker packages can be installed by following the instructions [here](https://docs.docker.com/engine/install/#server).

## 1. Build using script

If you want to build Calico using manual steps, go to STEP 2.

Use the following commands to build Calico using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Calico). Please make sure you have wget installed.

```bash
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Calico/3.32.2/build_calico.sh

# Build Calico
bash build_calico.sh   [Provide -t option for executing build with tests]
```

If the build and tests complete successfully, go to STEP 6. In case of error, check logs at `<source_root>/logs/` for more details or go to STEP 2 to follow manual build steps.

## 2. Install Dependencies

```bash
source "/etc/os-release"
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Calico/3.32.2/patch"
export DISTRO="$ID-$VERSION_ID"
```

### 2.1.  Install Basic Dependencies

* RHEL (8.10, 9.6, 9.7, 9.8)

  ```bash
  sudo yum install -y --allowerasing yum-utils curl git wget tar gcc glibc.s390x make which patch iproute-devel
  export CC=gcc
  ```

* RHEL (10.0, 10.1, 10.2)

  ```bash
  sudo dnf install -y --allowerasing curl git wget tar gcc glibc.s390x make which patch iproute-devel
  export CC=gcc
  ```

* SLES 15 SP7

  ```bash
  sudo zypper install -y curl git wget tar gcc glibc-devel-static make which patch iproute2
  export CC=gcc
  ```

* Ubuntu (22.04, 24.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y ca-certificates curl gnupg iproute2 patch git curl tar gcc wget make

  if [[ $DISTRO == "ubuntu-24.04" ]]; then
      sudo apt-get install -y libclang1-18
  else
      sudo apt-get install -y clang
  fi
  ```

## 3. Install prerequisites

### 3.1. Install Curl (Only for RHEL 8.10)

  ```bash
  sudo yum install -y libpsl-devel openssl-devel autoconf automake libtool
  git clone -b curl-8_6_0 --depth 1 https://github.com/curl/curl.git
  cd curl
  autoreconf -fi
  ./configure --prefix=/usr/local --with-openssl
  make -j$(nproc)
  sudo make install
  export PATH=/usr/local/bin/curl:$PATH
  ```

### 3.2. Install Go 1.25.14

```bash
cd $SOURCE_ROOT
export GO_VERSION="1.25.14"
export INSTALL_DIR="${SOURCE_ROOT}/${GO_VERSION}"
export GOROOT=${INSTALL_DIR}
sudo mkdir -p "${INSTALL_DIR}"
wget -q https://go.dev/dl/go"$GO_VERSION".linux-s390x.tar.gz
chmod ugo+r go"$GO_VERSION".linux-s390x.tar.gz
sudo tar -C "${INSTALL_DIR}" --strip-components=1 -xzf go"$GO_VERSION".linux-s390x.tar.gz
export PATH="$GOROOT/bin:$PATH"
sudo update-alternatives --install /usr/bin/s390x-linux-gnu-gcc s390x-linux-gnu-gcc /usr/bin/gcc 100 # (Only on RHEL and SLES)
go version
```

### 3.3. Export Go path
```bash
mkdir $SOURCE_ROOT/go
export GOPATH=$SOURCE_ROOT/go
```

## 4. Build required components and images

### 4.1. Download Calico source code and apply patches

```bash
git clone -b v3.32.2 https://github.com/projectcalico/calico $GOPATH/src/github.com/projectcalico/calico
cd $GOPATH/src/github.com/projectcalico/calico
curl -s $PATCH_URL/calico.patch | git apply --ignore-whitespace -
curl -s $PATCH_URL/cgroup.patch | git apply --ignore-whitespace - #for RHEL 8.10
```

### 4.2. Build Calico node and felix images

```bash
cd $GOPATH/src/github.com/projectcalico/calico/node
ARCH=s390x make image

cd $GOPATH/src/github.com/projectcalico/calico
ARCH=s390x make -C felix image
```

### 4.3. Apply docker tag

Apply docker tag to label the node image with the version.

```bash
docker tag calico/node:latest-s390x quay.io/calico/node:v3.32.2
```

### 4.4. Verify Calico node image

Confirm that the `calico/node` image was built and tagged successfully:

```bash
docker images | grep calico/node
```

## 5. Calico testcases (Optional)

### 5.1. Build docker:25 image for s390x

```bash
cd $SOURCE_ROOT
git clone https://github.com/docker-library/docker.git
cd docker && git checkout ad85990
curl -s $PATCH_URL/docker.patch | git apply --ignore-whitespace -
cd 25/cli/
docker build -t docker-s390x:25-23 .
```

### 5.2. Build Kind and kindest/node image

```bash
cd $SOURCE_ROOT
wget -O build_kind.sh https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Kind/0.32.0/build_kind.sh

# SLES only
if [[ $DISTRO == "sles-15.7" ]]; then
    export GOFLAGS="-buildvcs=false"
fi

bash build_kind.sh -y
cd $SOURCE_ROOT/kind/bin/
chmod +x ./kind
sudo cp ./kind /usr/local/bin/kind
kind --version
```

Build the cross image:

```bash
cd $SOURCE_ROOT
git clone -b v0.19.0 --depth 1 https://github.com/kubernetes/release.git
cd release
curl -s https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Kind/0.32.0/patch/release.patch | git apply --ignore-whitespace -
export REGISTRY=local
docker buildx inspect
cd images/build/cross/
TARGETPLATFORM=s390x make container
```

Build the kindest/node images:

```bash
cd $SOURCE_ROOT
git clone -b v1.36.1 --depth 1 https://github.com/kubernetes/kubernetes.git
cd kubernetes
sed -i 's,v1.36.0-go1.26.2-bullseye.0,v1.36.0-go1.26.2-trixie.0,g' build/build-image/cross/VERSION
docker buildx use default
KUBE_CROSS_IMAGE=${REGISTRY}/kube-cross-s390x kind build node-image --image kindest/node:v1.35.0
KUBE_CROSS_IMAGE=${REGISTRY}/kube-cross-s390x kind build node-image --image kindest/node:v1.35.1
docker tag kindest/node:v1.35.0 ${REGISTRY}/kindest/node:v1.35.0
docker tag kindest/node:v1.35.1 ${REGISTRY}/kindest/node:v1.35.1
```

### 5.3. Pull etcd image

```bash
docker pull quay.io/coreos/etcd:v3.5.24-s390x
```

### 5.4. Execute Calico Tests

Execute test cases for Calico components:

```bash
cd $GOPATH/src/github.com/projectcalico/calico/node
ARCH=s390x make test_image
ARCH=s390x make test

cd $GOPATH/src/github.com/projectcalico/calico/felix
ARCH=s390x GINKGO_ARGS="--repeat=3" make ut

cd $GOPATH/src/github.com/projectcalico/calico/kube-controllers
ARCH=s390x GINKGO_ARGS="--ginkgo.flake-attempts=3" make test

cd $GOPATH/src/github.com/projectcalico/calico/calicoctl
ARCH=s390x make test

cd $GOPATH/src/github.com/projectcalico/calico/cni-plugin
ARCH=s390x make test

cd $GOPATH/src/github.com/projectcalico/calico/confd
ARCH=s390x GINKGO_ARGS="--ginkgo.flake-attempts=3" make ut

cd $GOPATH/src/github.com/projectcalico/calico/app-policy
ARCH=s390x GINKGO_ARGS="--ginkgo.flake-attempts=3" make ut

cd $GOPATH/src/github.com/projectcalico/calico/apiserver
ARCH=s390x GINKGO_ARGS="--ginkgo.flake-attempts=3" make test

cd $GOPATH/src/github.com/projectcalico/calico/api
ARCH=s390x GINKGO_ARGS="--ginkgo.flake-attempts=3" make test

cd $GOPATH/src/github.com/projectcalico/calico/typha
ARCH=s390x GINKGO_ARGS="--ginkgo.flake-attempts=3" make ut

cd $GOPATH/src/github.com/projectcalico/calico/pod2daemon
ARCH=s390x GINKGO_ARGS="--ginkgo.flake-attempts=3" make test

cd $GOPATH/src/github.com/projectcalico/calico/libcalico-go
ARCH=s390x GINKGO_ARGS="--ginkgo.flake-attempts=3" make ut
```

### 5.5. Verify test results

Test results for individual components can be found in their respective repository under `report` folder.

Following example shows how to rerun a failing test cases in `Node` module:

```bash
cd $GOPATH/src/github.com/projectcalico/calico/node
ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x make st ST_TO_RUN="tests/st/bgp/test_ipip.py:TestIPIP.test_gce_rr_1"
```

For example, expected output for a successful `Node` test case result:

```log
----------------------------------------------------------------------
XML: /code/report/nosetests.xml
[success] 100.00% tests.st.bgp.test_single_route_reflector.TestSingleRouteReflector.test_bird_single_route_reflector: 90.3319s
----------------------------------------------------------------------
Ran 1 test in 90.601s

OK
make stop-etcd
make[1]: Entering directory '/home/test/go/src/github.com/projectcalico/calico/node'
calico-etcd
make[1]: Leaving directory '/home/test/go/src/github.com/projectcalico/calico/node'
```

_**Note:**_

- Intermittent test failures may be observed across components (`Node`, `Felix`, `Typha`, `Kube-controllers`, `Libcalico-go`). Each run may produce different failures, but all pass on rerun.
- If a previous test run failed, stale containers (etcd, apiserver, felix, control-plane etc.) may be still running and cause subsequent component tests to fail. Before rerunning, clean them first:
  ```bash
  docker ps -a --format '{{.Names}}' | grep -E 'etcd|apiserver|felix|control' | xargs -r docker rm -f
  ```
- Increase `open files` `ulimit` setting if test fails with `too many open files` error.

## 6. Calico Integration

Please refer to [Calico with Kubernetes](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Kubernetes) for more information.

## References:

- https://github.com/projectcalico
