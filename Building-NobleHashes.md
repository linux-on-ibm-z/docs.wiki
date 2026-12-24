# Building noble-hashes

The instructions provided below specify the steps to install [noble-hashes](https://github.com/paulmillr/noble-hashes) version 2.5.0 on Linux on IBM Z for following distributions:

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
* SLES (15 SP7,16)
* Ubuntu (22.04, 24.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Install noble-hashes

### 1. Install build dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)

  ```bash
  sudo yum module enable nodejs:20 # Only for RHEL 8.10 and 9.x
  sudo yum install -y tar xz wget curl git nodejs npm
  ```

* SLES (15 SP7,16)

  ```bash
  sudo zypper install -y nodejs22 npm22 tar xz wget curl git
  ```

* Ubuntu (22.04, 24.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y tar xz-utils wget curl git
  wget https://nodejs.org/dist/v22.24.0/node-v22.24.0-linux-s390x.tar.xz
  tar xf node-v22.24.0-linux-s390x.tar.xz
  export PATH=$SOURCE_ROOT/node-v22.24.0-linux-s390x/bin:$PATH
  ```

### 2. Download noble-hashes

```bash
npm install @noble/hashes
```

### 3. Verification(Optional)

```bash
npm show @noble/hashes version
```
The output should be similar to:
```bash
2.5.0
```

## References:

* https://paulmillr.com/noble
* https://github.com/paulmillr/noble-hashes
