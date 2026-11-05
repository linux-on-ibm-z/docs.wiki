# Building PM2

The instructions provided below specify the steps to build [PM2](https://pm2.keymetrics.io/) latest version on Linux on IBM Z for following distributions:
* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
* SLES (15 SP7, 16)
* Ubuntu (22.04, 24.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

_**Note:** PM2(v7.1.2) was verified at the time of creation of these instructions_

### 1. Install PM2
#### 1.1. Install dependencies

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
```bash
  sudo yum install -y wget tar xz
```

* SLES (15 SP7, 16)
```bash
  sudo zypper install -y wget tar xz npm22
```
* Ubuntu(22.04, 24.04)

```bash
  sudo apt-get update
  sudo apt-get install -y wget tar xz-utils
```


* Install Node.js  (For RHEL and Ubuntu)
```bash
  export SOURCE_ROOT=/<source_root>/
  cd $SOURCE_ROOT
  wget https://nodejs.org/dist/v18.20.4/node-v18.20.4-linux-s390x.tar.xz
  tar xf node-v18.20.4-linux-s390x.tar.xz
  mv node-v18.20.4-linux-s390x nodejs
  export PATH=$SOURCE_ROOT/nodejs/bin:$PATH
```

#### 1.2. Install PM2
```bash
  npm install pm2 -g           # For RHEL and Ubuntu
  sudo npm install pm2 -g      # For SLES
```

### 2. Verification(Optional)
Please refer to [PM2 - Quick Start](https://pm2.keymetrics.io/docs/usage/quick-start/) for verification.

### References
- <http://pm2.keymetrics.io/>
