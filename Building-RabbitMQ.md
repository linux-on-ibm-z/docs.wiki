# Building RabbitMQ

Below versions of RabbitMQ is available in respective distributions at the time of creation of these build instructions:

* SLES 15 SP7 has `3.8.11`
* SLES 16 has `4.1.5`
* Ubuntu 22.04 has `3.9.27-0`
* Ubuntu 24.04 has `3.12.1-1`


The instructions provided below specify the steps to build [RabbitMQ](https://rabbitmq.com/) version 4.3.6 on Linux on IBM Z for the following distributions:
*	RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
*	SLES (15 SP7, 16)
*	Ubuntu (22.04, 24.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build and Install RabbitMQ

### 1.1. Build using script

If you want to build RabbitMQ using manual steps, go to STEP 1.2.

Use the following commands to build RabbitMQ using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/RabbitMQ). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/RabbitMQ/4.3.6/build_rabbitmq.sh

# Build RabbitMQ
bash build_rabbitmq.sh

```

If the build completes successfully, go to STEP 2. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

### 1.2. Install dependencies
  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```  

* RHEL 8.10
  ```
  sudo yum install -y sed glibc-common gcc gcc-c++ gzip findutils zip unzip libxslt xmlto patch subversion ca-certificates xz xz-devel git wget tar make curl java-1.8.0-openjdk java-1.8.0-openjdk-devel perl openssl-devel ncurses-devel ncurses unixODBC unixODBC-devel glibc-locale-source glibc-langpack-en python3 rsync hostname diffutils p7zip p7zip-plugins
  sudo alternatives --set python /usr/bin/python3
  ```
* RHEL (9.6, 9.7, 9.8)
  ```
  sudo yum install -y sed glibc-common gcc gcc-c++ gzip findutils zip unzip libxslt xmlto patch subversion ca-certificates xz xz-devel git wget tar make curl java-1.8.0-openjdk java-1.8.0-openjdk-devel perl openssl-devel ncurses-devel ncurses unixODBC unixODBC-devel glibc-locale-source glibc-langpack-en python3 rsync hostname diffutils p7zip p7zip-plugins
  ```
* RHEL (10.0, 10.1, 10.2)
  ```
  sudo yum install -y sed glibc-common gcc gcc-c++ gzip findutils zip unzip libxslt xmlto patch subversion ca-certificates xz xz-devel git wget tar make curl java-21-openjdk java-21-openjdk-devel perl openssl-devel ncurses-devel ncurses unixODBC unixODBC-devel glibc-locale-source glibc-langpack-en python3 rsync hostname diffutils p7zip p7zip-plugins
  ```
  
* SLES 15 SP7
  ```
  sudo zypper install -y rsync make tar wget gcc gcc-c++ glibc-locale glibc-i18ndata sed curl zip unzip libxslt xsltproc patch subversion procps git-core python3-devel python3-xml java-1_8_0-openjdk  java-1_8_0-openjdk-devel perl ncurses-devel unixODBC unixODBC-devel xz gzip gawk net-tools libnghttp2-devel p7zip-full
  sudo ln -sf /usr/bin/python3 /usr/bin/python
  ```

* SLES 16
  ```
  sudo zypper install -y rsync make tar wget gcc gcc-c++ glibc-locale glibc-i18ndata sed curl zip unzip libxslt xsltproc patch subversion procps git-core python3-devel python3-xml java-21-openjdk java-21-openjdk-devel perl ncurses-devel unixODBC unixODBC-devel xz gzip gawk net-tools libnghttp2-devel p7zip-full
  sudo ln -sf /usr/bin/python3 /usr/bin/python
  ```

* Ubuntu (22.04, 24.04)
  ```
  sudo apt-get update
  sudo apt-get install -y locales openssl wget tar xz-utils make python3 xsltproc rsync git zip sed perl gcc g++ libncurses-dev libncurses5-dev unixodbc unixodbc-dev libssl-dev openjdk-8-jdk libxml2-utils p7zip-full
  sudo ln -sf /usr/bin/python3 /usr/bin/python
  ```

* Install Erlang 27.3

  ```bash
  wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/refs/heads/master/Erlang/27.3/build_erlang.sh
  
  # Build and install Erlang
  bash build_erlang.sh
  bash build_erlang.sh -j OpenJDK21            #for RHEL (10.0, 10.1, 10.2)
  ```

### 1.3. Set environment variables

  ```bash
  export ERL_TOP=/usr/local/erlang
  export PATH=$PATH:$ERL_TOP/bin  
  sudo localedef -c -f UTF-8 -i en_US en_US.UTF-8
  export LC_ALL=en_US.UTF-8
  ```
### 1.4. Install Elixir
  ```bash
  cd $SOURCE_ROOT
  git clone --depth 1 -b v1.18.3 https://github.com/elixir-lang/elixir.git
  cd elixir
  make
  sudo env PATH=$PATH make install
  export PATH=/usr/local/bin:$PATH
  elixir --version
  ```

### 1.5. Download the source and build RabbitMQ Server
  ```bash
  cd $SOURCE_ROOT
  git clone -b v4.3.6 https://github.com/rabbitmq/rabbitmq-server.git
  cd rabbitmq-server
  make
  sudo env PATH=$PATH make install   # For RHEL and SLES
  sudo make install                  # For Ubuntu 22.04, 24.04
  ```

## 2. Start RabbitMQ server(Optional)

### 2.1. Running RabbitMQ from source
  ```bash
  cd $SOURCE_ROOT/rabbitmq-server
  sudo env PATH=$PATH make run-broker
  ```

### 2.2. Running RabbitMQ from script
  * Create directory for RabbitMQ
    ```
    sudo mkdir /etc/rabbitmq
    ```

    _**Note:** RabbitMQ comes with default built-in settings which will be sufficient for running your RabbitMQ server effectively. In case you need to customize the settings for the RabbitMQ server, copy the `rabbitmq.config` file into `/etc/rabbitmq` directory._

  * Enable RabbitMQ management plugin and start RabbitMQ server
    ```bash
    cd $SOURCE_ROOT/rabbitmq-server
    sudo ln -s $PWD/plugins deps/rabbit/plugins
    sudo mkdir -p ${SOURCE_ROOT}/rabbitmq-server/deps/rabbit/
    cp -r escript/ ${SOURCE_ROOT}/rabbitmq-server/deps/rabbit/
    sudo deps/rabbit/scripts/rabbitmq-plugins enable rabbitmq_management
    sudo deps/rabbit/scripts/rabbitmq-server
    ```  

_**Note:**_  
	_RabbitMQ management UI is available at `http://localhost:15672`_  
	_If build fails with `erl: not found` use below command._  
	```  
	sudo deps/rabbit/scripts/rabbitmq-server -detached  
	```  

## References:
- http://www.rabbitmq.com/
- https://www.rabbitmq.com/which-erlang.html#compatibility-matrix
