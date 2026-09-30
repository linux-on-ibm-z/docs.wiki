# Building Erlang

Below versions of Erlang are available in respective distributions at the time of creation of these build instructions:

*   RHEL 8.10 has `22.0.7`
*   RHEL (9.6, 9.7, 9.8) have `26.2.5`
*   SLES 15 SP7 has `23.3.4.19`
*   SLES 16 has `27.1.3`
*   Ubuntu 22.04 has `24.2.1`
*   Ubuntu 24.04 has `25.3.2.8`

The instructions provided below specify the steps to build [Erlang](https://www.erlang.org/) version 29.1.1 on Linux on IBM Z for following distributions:
*   RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
*   SLES (15 SP7, 16)
*   Ubuntu (22.04, 24.04)

_**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build using script

If you want to build erlang using manual steps, go to STEP 1.2.

Use the following commands to build erlang using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Erlang). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Erlang/29.1.1/build_erlang.sh

# Build erlang
bash build_erlang.sh   #[Provide -t option for executing build with tests and -j to specify java to be used from { IBM_Semeru_8, IBM_Semeru_11, Eclipse_Adoptium_Temurin_11, OpenJDK8, OpenJDK11, IBM_Semeru_17, IBM_Semeru_21, IBM_Semeru_25, Eclipse_Adoptium_Temurin_17, Eclipse_Adoptium_Temurin_21, Eclipse_Adoptium_Temurin_25, OpenJDK8, OpenJDK11, OpenJDK17, OpenJDK21, OpenJDK25 }]
```

If the build completes successfully, go to STEP 1.6. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

## 2. Install Dependencies
```
export SOURCE_ROOT=/<source_root>/
```
### 2.1. Install Basic Dependencies
*   RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)

        sudo yum install -y autoconf flex gawk gcc gcc-c++ gzip libxml2-devel libxslt ncurses-devel openssl-devel make tar unixODBC-devel wget
	
*   SLES (15 SP7, 16)
    
        sudo zypper install -y autoconf flex gawk libopenssl-devel gcc gcc-c++ gzip libxml2-devel libxslt-tools ncurses-devel make tar unixODBC-devel wget
	
*   Ubuntu (22.04, 24.04)
    
        sudo apt-get update
        sudo apt-get install -y curl autoconf fop flex gawk gcc g++ gzip libncurses-dev libssl-dev libxml2-utils make tar unixodbc-dev wget xsltproc pkg-config
        
### 2.2. Install Java
*   With IBM Semeru Runtime 
	* Download and install IBM Semeru Runtime (Java 8 or 11 or 17 or 21 or 25) on all above mentioned distributions from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

*   With Eclipse Adoptium Temurin Runtime
	* Download and install Eclipse Adoptium Temurin Runtime (Java 11 or 17 or 21 or 25) from [here](https://adoptium.net/temurin/releases/?variant=openjdk11&jvmVariant=hotspot&os=linux&arch=s390x&package=jdk).
	
* With OpenJDK 8
  * RHEL (8.10, 9.6, 9.7, 9.8)
    ```bash
    sudo yum install -y java-1.8.0-openjdk-devel 
    ```
  * SLES 15 SP7
    ```bash
    sudo zypper install -y java-1_8_0-openjdk-devel
    ```
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-8-jdk
    ```

* With OpenJDK 11
  * RHEL (8.10, 9.6, 9.7, 9.8)
    ```bash
    sudo yum install -y java-11-openjdk-devel 
    ```
  * SLES 15 SP7
    ```bash
    sudo zypper install -y java-11-openjdk-devel
    ```
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-11-jdk
    ```
    
* With OpenJDK 17
  * RHEL (8.10, 9.6, 9.7, 9.8)
    ```bash
    sudo yum install -y java-17-openjdk-devel 
    ```
  * SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y --auto-agree-with-licenses java-17-openjdk java-17-openjdk-devel
    ```
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-17-jdk
    ```    
    
* With OpenJDK 21
  * RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
    ```bash
    sudo yum install -y java-21-openjdk-devel
    ```
  * SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y --auto-agree-with-licenses java-21-openjdk java-21-openjdk-devel
    ```    
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-21-jdk
    ```    

* With OpenJDK 25
  * RHEL (9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
    ```bash
    sudo yum install -y java-25-openjdk-devel
    ```
  * SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y --auto-agree-with-licenses java-25-openjdk java-25-openjdk-devel
    ```    
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-25-jdk
    ```    

_**Note:** At the time of creation of these build instructions, ErLang was verified with `IBM Semeru Runtime Open Edition (build jdk8u482-b08.1_openj9-0.57.0)`, `IBM Semeru Runtime Open Edition (build jdk-11.0.30+7.1_openj9-0.57.0)`,`IBM Semeru Runtime Open Edition (build jdk-17.0.18+8.1_openj9-0.57.0)`, `IBM Semeru Runtime Open Edition (build jdk-21.0.10+7.1_openj9-0.57.0)`, `IBM Semeru Runtime Open Edition (build jdk-25.0.2+10.1_openj9-0.57.0)`, `Eclipse Adoptium Temurin Runtime (build jdk-11.0.30+7)`, `Eclipse Adoptium Temurin Runtime (build jdk-17.0.18+8)`, `Eclipse Adoptium Temurin Runtime (build jdk-21.0.10+7)`, `Eclipse Adoptium Temurin Runtime (build jdk-25.0.2+10)`, `OpenJDK 8 (latest distro provided version)`, `OpenJDK 11 (latest distro provided version)`, `OpenJDK 17 (latest distro provided version)`, `OpenJDK 21 (latest distro provided version)`, `OpenJDK 25 (latest distro provided version)`._

### 2.3. Set JAVA_HOME and PATH

```shell
export JAVA_HOME=<Path to Java>
export PATH=$JAVA_HOME/bin:$PATH
```

## 3. Build and Install
 
```
cd $SOURCE_ROOT
wget https://github.com/erlang/otp/releases/download/OTP-29.1.1/otp_src_29.1.1.tar.gz
tar -xzf otp_src_29.1.1.tar.gz
cd otp_src_29.1.1
./configure --prefix=/usr
make
sudo make install
```

## 4. Verify build (Optional)

Start the Erlang shell

```
erl --version
```
You should see a shell shown below:
```
Erlang/OTP 29 [erts-16.3] [source] [64-bit] [smp:16:16] [ds:16:16:10] [async-threads:1]

Eshell V16.3 (press Ctrl+G to abort, type help(). for help)
1>
```

## 5. Testing (Optional)

Run the smoke tests

```
cd $SOURCE_ROOT/otp_src_29.1.1
export ERL_TOP=`pwd`
make release_tests
cd release/tests/test_server
$ERL_TOP/bin/erl -s ts install -s ts smoke_test batch -s init stop
```
_**Note:**_ 
- _`$ERL_TOP/bin/erl` command requires an interactive shell, so use `$ERL_TOP/bin/erl -noshell` to avoid interactive shell issues in non-interactive environments._

## References:
- [https://github.com/erlang/otp/wiki/Running-tests](https://github.com/erlang/otp/wiki/Running-tests)
- [http://erlang.org/doc/installation_guide/INSTALL.html](http://erlang.org/doc/installation_guide/INSTALL.html)
