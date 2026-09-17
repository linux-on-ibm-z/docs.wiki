# Building Ruby

Below versions of Ruby are available in respective distributions at the time of creation of these build instructions:

*    RHEL 8.10 has `2.5.9`
*    RHEL (9.6, 9.7, 9.8) have `3.0.7`
*    RHEL (10.0, 10.1, 10.2) have `3.3.10`
*    SLES 15 SP7 has `2.5.1-21`
*    SLES 16.0 has `3.4-160000.2.2`
*    Ubuntu 22.04 has `3.0`
*    Ubuntu 24.04 has `3.2`

The instructions provided below specify the steps to build [Ruby](https://www.ruby-lang.org/en/) version 4.0.7 on Linux on IBM Z following distributions:
*    RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
*    SLES (15 SP7, 16.0)
*    Ubuntu (22.04, 24.04)


_**General Notes:**_

*  _When following the steps below please use a standard permission user unless otherwise specified._

*  _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### 1.  Build using script

If you want to build Ruby using manual steps, go to STEP 2.

Use the following commands to build Ruby using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Ruby). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Ruby/4.0.7/build_ruby.sh

# Build Ruby
bash build_ruby.sh   [Provide -t option for executing build with tests]

```

If the build completes successfully, go to STEP 7. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### 2.   Install dependencies
  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```

* RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)

  ```bash
  sudo yum install -y bison flex openssl-devel readline-devel gdbm-devel gcc make wget tar libyaml-devel
  ```

* SLES ( 15 SP7, 16)

  ```bash
  sudo zypper install -y bison flex libopenssl-devel readline-devel gdbm-devel gcc make wget tar gzip gawk libyaml-devel
  ```

* Ubuntu (22.04, 24.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y gcc make libc6-dev wget tar bison flex openssl libssl-dev libdb-dev libgdbm-dev libreadline-dev libyaml-dev
  ```


### 3. Download Ruby source code
```bash
cd $SOURCE_ROOT
wget http://cache.ruby-lang.org/pub/ruby/4.0/ruby-4.0.7.tar.gz
tar zxf ruby-4.0.7.tar.gz
cd ruby-4.0.7
```

### 4. Configure and Build Ruby
```bash
export LANG=C.UTF-8
export LC_ALL=C.UTF-8
export LC_CTYPE=C.UTF-8
./configure
make
```

### 5. Install Ruby
```bash
sudo make install
```
   _**Note:** Add `/usr/local/bin` to PATH environment variable if not already present_

### 6. Test the results (optional)
```bash
make test
```
   _**Note:** The tests should not report any failures_


### 7. Verify Ruby
```bash
ruby -v
gem env
```
   _**Note:** Rubygems support is contained as part of this build, so `gem env` should work_

## References:

- https://github.com/ruby/ruby  
- http://www.ruby-lang.org  
- http://www.ruby-lang.org/en/downloads  
