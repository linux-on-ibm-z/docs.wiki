# Building cAdvisor

Below versions of cAdvisor are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu 22.04 has `0.38.7`
*    SLES 15 SP7 has `0.60.6`
*    SLES 16 has `0.60.6`

The instructions provided below specify the steps to build [cAdvisor](https://github.com/google/cadvisor) version 0.61.1 on Linux on IBM Z for the following distributions:
* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
* SLES (15 SP7, 16)
* Ubuntu (22.04, 24.04)

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._     
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
* _It is recommended to use cadvisor >= 0.23.9 on Kernel version >= 4.4 for SLES & Ubuntu, Kernel version >= 3.10.0-366 for RHEL in order to avoid inconsistent fs usage data from device thin pool.  Click [here](https://github.com/google/cadvisor/issues/1409) for details._

### 1. Build using script

If you want to build cAdvisor using manual steps, go to STEP 2.

Use the following commands to build cAdvisor using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/cAdvisor). Please make sure you have wget installed.
    
```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/cAdvisor/0.61.1/build_cadvisor.sh

# Build cAdvisor
bash build_cadvisor.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 7. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### 2. Install the dependencies
  ```
  export SOURCE_ROOT=/<source_root>/
  ```

  * RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
    ```sh
    sudo yum install -y wget curl git gcc patch make
    ```

  * SLES (15 SP7, 16)
    ```sh
    sudo zypper install -y git wget tar curl gcc patch make findutils
    ```
    
  * Ubuntu (22.04, 24.04)
    ```sh
    sudo apt-get update
    sudo apt-get install -y wget git curl patch make gcc libc6-dev
    
    ```

  * Install Go v1.25.14
    ```sh
    cd $SOURCE_ROOT
    wget https://go.dev/dl/go1.25.14.linux-s390x.tar.gz
    tar -xzf go1.25.14.linux-s390x.tar.gz
    sudo rm -rf /usr/local/go /usr/bin/go
    sudo ln -sf $SOURCE_ROOT/go/bin/go /usr/bin/ 
    sudo ln -sf $SOURCE_ROOT/go/bin/gofmt /usr/bin/
    ```

### 3. Set environment variables
```sh
export GOPATH=$SOURCE_ROOT/go

# verify go version
go version
```

### 4. Clone the source code
```sh
mkdir -p $GOPATH/src/github.com/google
cd $GOPATH/src/github.com/google
git clone -b v0.61.1 https://github.com/google/cadvisor.git
cd $GOPATH/src/github.com/google/cadvisor/
```

### 5. Build cAdvisor
```sh
cd $GOPATH/src/github.com/google/cadvisor/
make build
sudo cp $GOPATH/src/github.com/google/cadvisor/_output/cadvisor /usr/bin/
```

### 6. Run unit tests (Optional)

* Apply the test patch

  `TestTopologyOnSystemZ` compares `topology[0]` and `topology[1]` without ordering them first.
  `GetTopology` builds that slice from a map, so on Linux on IBM Z the two nodes are returned in a
  non-deterministic order and the test fails intermittently. The patch sorts the topology by node
  id before the comparison, matching the idiom already used elsewhere in the same test file.

  ```sh
  cd $GOPATH/src/github.com/google/cadvisor
  curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/cAdvisor/0.61.1/patch/test.patch | git apply --ignore-whitespace -
  ```

* Run the tests

  ```sh
  cd $GOPATH/src/github.com/google/cadvisor
  make test
  ```
     
### 7. Run cAdvisor
```sh
sudo cadvisor
```

### 8. Access cAdvisor web user interface from browser
```sh
http://<host-ip>:<http-port>/
```
_**Note:**_ 
Default port number for cAdvisor is `8080`

#### References:
- https://github.com/google/cadvisor
- https://github.com/google/cadvisor/blob/master/docs/development/build.md
