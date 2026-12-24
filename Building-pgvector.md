# Building pgvector

Below versions of pgvector are available in respective distributions at the time of creation of these build instructions:
* RHEL (10.0, 10.2) have `1.0.0`
* SLES (15 SP7, 16) have `1.0.0`
* Ubuntu 24.04 has `0.6.0`

The instructions provided below specify the steps to build [pgvector](https://github.com/pgvector/pgvector) version 1.0.0 on Linux on IBM Z for following distributions:
* RHEL (8.10, 9.6, 9.8)
* Ubuntu (22.04, 24.04)

### _**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified_
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build using script

   If you want to build pgvector using manual steps, go to STEP 2.

   Use the following commands to build pgvector using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/pgvector). Please make sure you have wget installed.

   ```bash
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/pgvector/1.0.0/build_pgvector.sh

   # Build pgvector
   bash build_pgvector.sh   [Provide -t option for executing build with tests]
   ```

If the build completes successfully, go to STEP 4. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## 2. Install Dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

### 2.1.  Install Basic Dependencies

* RHEL (8.10, 9.6, 9.8)

  ```bash
  sudo yum install -y wget make gcc gcc-c++ git perl-IPC-Run diffutils perl-Test-Harness perl-core redhat-rpm-config bzip2
  ```

* Ubuntu 22.04

  ```bash
  sudo apt update && sudo apt install -y make gcc g++ git wget bzip2 build-essential libipc-run-perl
  ```

* Ubuntu 24.04

  ```bash
  sudo apt update && sudo apt install -y postgresql-16 postgresql-server-dev-16 make gcc g++ git build-essential libipc-run-perl
  ```

### 2.2.  Install POSTGRESQL (Only for RHEL and Ubuntu 22.04)

  pgvector 1.0.0 requires PostgreSQL 15 or later, so PostgreSQL 17.8 is built from source on these distributions (the default PostgreSQL on RHEL 9.x is 13 and on Ubuntu 22.04 is 14).

  ```bash
  cd $SOURCE_ROOT
  wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/PostgreSQL/17.8/build_postgresql.sh
  sed -i 's/"rhel-9.6"/"rhel-9.6" | "rhel-9.8"/' build_postgresql.sh   #only for RHEL 9.8
  bash build_postgresql.sh
  export PATH=/usr/local/pgsql/bin:$PATH
  ```

## 3. Build pgvector

### 3.1. Download pgvector

  ```bash
  cd $SOURCE_ROOT
  git clone -b v1.0.0 https://github.com/pgvector/pgvector.git
  cd pgvector
  ```

### 3.2. Build pgvector

  ```bash
  make
  sudo make install    #Ubuntu 24.04
  sudo env "PATH=$PATH" make install   #for RHEL and Ubuntu 22.04
  ```

## 4. Verify (Optional)

  Please refer to [Getting started guide](https://github.com/pgvector/pgvector#getting-started) for more information.

## 5. Testing (Optional)

### 5.1. Run regression tests (start postgresql)

  ```bash
  cd $SOURCE_ROOT/pgvector
  export PGHOST=/tmp  #RHEL and Ubuntu 22.04 (PostgreSQL built from source)
  make installcheck
  ```

### 5.2. Run TAP tests

  ```bash
  #for Ubuntu 24.04
  cd $SOURCE_ROOT/pgvector
  make prove_installcheck

  #for RHEL and Ubuntu 22.04
  cd $SOURCE_ROOT
  wget https://ftp.postgresql.org/pub/source/v17.8/postgresql-17.8.tar.bz2
  tar -xf postgresql-17.8.tar.bz2
  export PERL5LIB=$SOURCE_ROOT/postgresql-17.8/src/test/perl
  cd $SOURCE_ROOT/pgvector
  make prove_installcheck PROVE_FLAGS="-I $SOURCE_ROOT/postgresql-17.8/src/test/perl -I ./test/perl"
  ```

## References:

* <https://github.com/pgvector/pgvector>
* <https://github.com/pgvector/pgvector#getting-started>