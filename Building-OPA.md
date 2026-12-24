# Building OPA

The instructions specify the steps to build [OPA](https://www.openpolicyagent.org/) version 1.23.2 on Linux on IBM Z for following distributions:

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
* SLES (15 SP7, 16)
* Ubuntu (22.04, 24.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build environment set up

### Prerequisites

1. For RHEL and Ubuntu distributions, Docker can be installed by following the instructions here:
   https://docs.docker.com/engine/install/#server

2. For SLES distribution, Docker can be installed directly using the system package manager.

Ensure that Docker-CE is installed. Ensure the current user belongs to group docker.

## 2. Build using script

If you want to build OPA using manual steps, go to STEP 3.

Use the following commands to build OPA using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/OPA). Please make sure you have `wget` installed.

```bash
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/OPA/1.23.2/build_opa.sh

# Build OPA
bash build_opa.sh   [Provide -t option for executing build with tests]
```

If the build and tests complete successfully, go to STEP 6. In case of error, check logs at `<source_root>/logs/` for more details or go to STEP 3 to follow manual build steps.

## 3. Install the system dependencies

```bash
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/OPA/1.23.2/patch"
export DOCKER_BASE_IMAGE="gcr.io/distroless/static:latest"
export DOCKER_DEBUG_BASE_IMAGE="gcr.io/distroless/static:debug"
export NODE_IMAGE="node:14-bullseye"
```

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)

  ```bash
  sudo yum install -y gcc git make python3 python3-pip tar wget xz perl-Digest-SHA
  ```
* SLES (15 SP7, 16)

  ```bash
  sudo zypper install -y git wget curl make gcc gcc-c++ python3 python3-pip tar gzip which patch diffutils findutils hostname sudo gawk
  ```
* Ubuntu (22.04, 24.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y build-essential git curl python3 python3-pip tar wget
  ```

## 4. Install prerequisites

### 4.1. Install Go 1.27.5

```bash
GO_VERSION=1.27.5
cd $SOURCE_ROOT
wget -q https://go.dev/dl/go"${GO_VERSION}".linux-s390x.tar.gz
chmod ugo+r go"${GO_VERSION}".linux-s390x.tar.gz
sudo mkdir -p /usr/local/go-${GO_VERSION}
sudo tar -C /usr/local/go-${GO_VERSION} --strip-components=1 -xzf go${GO_VERSION}.linux-s390x.tar.gz

export GOROOT="/usr/local/go-${GO_VERSION}"
export PATH="$GOROOT/bin:$PATH"
go version
```

## 5. Build OPA

### 5.1. Build OPA from source

```bash
cd $SOURCE_ROOT
git clone --depth 1 -b v1.23.2 https://github.com/open-policy-agent/opa.git
cd opa
curl -sSL $PATCH_URL/opa.patch | git apply -
make -C wasm builder
make ci-build-linux ci-build-linux-static
```

**Note:**

* `make -C wasm builder` builds the OPA WASM builder Docker image locally, since the upstream `openpolicyagent/opa-wasm-builder` image is not published for s390x.
* The exported `DOCKER_BASE_IMAGE` and `DOCKER_DEBUG_BASE_IMAGE` variables make the OPA Docker images use the distroless static base images, which are available for s390x.
* The exported `NODE_IMAGE` variable makes the WASM tests use the `node:14-bullseye` image, which is available for s390x.

### 5.2. Build OPA Docker image

```bash
cd $SOURCE_ROOT/opa
make image-quick
```

### 5.3. Run OPA tests (Optional)

#### 5.3.1. Run unit tests

```bash
cd $SOURCE_ROOT/opa
make test
```

## 6. Verify (Optional)

```bash
cd $SOURCE_ROOT/opa
./opa_linux_s390x run
```

Please refer to [Install and Run OPA](https://www.openpolicyagent.org/docs#install-and-run-opa) for more information

## Reference:

- https://www.openpolicyagent.org/docs/contrib-development
