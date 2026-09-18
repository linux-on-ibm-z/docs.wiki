# Building ANTLR v4.13.2

Below are the versions of [ANTLR (ANother Tool for Language Recognition)](https://www.antlr.org) that are available in their respective distributions at the time of creation of these build instructions:

* Ubuntu 22.04 has `4.7.2-5`
* Ubuntu 24.04 has `4.9.2-2`

The instructions provided below specify the steps to build ANTLR v4.13.2 on Linux on IBM Z for the following distributions:
* RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
* SLES (15 SP7, 16)
* Ubuntu (22.04, 24.04)

If only the Java runtime is required, then the pre-built jars for ANTLR version 4.13.2 can be downloaded from [here](https://www.antlr.org/download.html).

If you want to build AntLR4 using manual steps, go to STEP 1

Use the following commands to build AntLR4 using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/AntLR). Please make sure you have wget installed.
```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/AntLR/4.13.2/build_antlr4.sh

# Build antlr4, skipping test cases
bash build_antlr4.sh [Provide -j (Semeru11|Semeru17|Semeru21|Temurin11|Temurin17|Temurin21|OpenJDK11|OpenJDK17|OpenJDK21) option for building with specific java]
```

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Install dependencies.

*   RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
    ```bash
    sudo yum install -y wget tar which curl diffutils --allowerasing
    ```

*   SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y wget gzip tar curl xz diffutils
    ```

*   Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get update
    sudo apt-get install -y wget tar curl diffutils
    ```

## 2. Install Java

### 2.1. Download and install Java

*   With IBM Semeru Runtime

    * Download and install IBM Semeru Runtime (Java 11, 17, 21) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
     

*   With Eclipse Adoptium Temurin Runtime

    * Download and install Eclipse Adoptium Temurin Runtime (Java 11, 17, 21) from [here](https://adoptium.net/temurin/releases/).


*  With OpenJDK 11:

    *   RHEL (8.10, 9.6, 9.7, 9.8)
        ```bash
        sudo yum install -y java-11-openjdk-devel
        ```
        
    *   SLES 15 SP7
        ```bash
        sudo zypper install -y java-11-openjdk java-11-openjdk-devel
        ```
        
    *   Ubuntu (22.04, 24.04)
        ```bash
        sudo apt-get update
        sudo apt-get install -y openjdk-11-jre openjdk-11-jdk
        ```
*  With OpenJDK 17:

    *   RHEL (8.10, 9.6, 9.7, 9.8)
        ```bash
        sudo yum install -y java-17-openjdk-devel 
        ```
        
    *   SLES (15 SP7, 16)
        ```bash
        sudo zypper install -y java-17-openjdk java-17-openjdk-devel
        ```
        
    *   Ubuntu (22.04, 24.04)
        ```bash
        sudo apt-get update
        sudo apt-get install -y openjdk-17-jre openjdk-17-jdk
        ```
*  With OpenJDK 21:

    *   RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
        ```bash
        sudo yum install -y java-21-openjdk-devel
        ```
        
    *   SLES (15 SP7, 16)
        ```bash
        sudo zypper install -y java-21-openjdk java-21-openjdk-devel
        ```
        
    *   Ubuntu (22.04, 24.04)
        ```bash
        sudo apt-get update
        sudo apt-get install -y openjdk-21-jre openjdk-21-jdk
        ```


_**Note:** At the time of creation of these build instructions, ANTLR was verified with  `Eclipse Adoptium Temurin Runtim (build 11.0.32+9, 17.0.20+8, 21.0.12+8)` and `IBM Semeru Runtime Open Edition (build 11.0.32+9, 17.0.20+8, 21.0.12+8)`._

### 2.2. Set Environment variables

```bash
export SOURCE_ROOT=/<source_root>/
export JAVA_HOME=<path to installed java>
export PATH=$JAVA_HOME/bin:$PATH
```

## 3. If only the ANTLR Java runtime is required

### 3.1. Download and install ANTLR pre-built binaries
```bash
cd $SOURCE_ROOT
curl -s -S -L -O https://www.antlr.org/download/antlr-4.13.2-complete.jar
JAR=$SOURCE_ROOT/antlr-4.13.2-complete.jar
export CLASSPATH=".:$JAR:$CLASSPATH"
```

### 3.2. Test the ANTLR tool and Java runtime
Test the tool and runtime using the example provided [here](https://github.com/antlr/antlr4/blob/4.13.2/doc/getting-started.md).

```bash
alias antlr4='java -Xmx500M -cp $CLASSPATH org.antlr.v4.Tool'
alias grun='java -Xmx500M -cp $CLASSPATH org.antlr.v4.gui.TestRig'

cd $SOURCE_ROOT
mkdir antlrtest
cd antlrtest
cat > Hello.g4 <<'EOF'
  grammar Hello;
  r  : 'hello' ID ;
  ID : [a-z]+ ;
  WS : [ \t\r\n]+ -> skip ;
EOF

antlr4 Hello.g4
javac Hello*.java
diff -w <(grun Hello r -tree <<<"hello world") <(echo "(r hello world)")
```
## 4. If other ANTLR runtimes are required

### 4.1. Install the required packages

* RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
```bash
sudo yum install -y unzip xz libuuid-devel curl wget git make diffutils gcc gcc-c++ python3 cmake \
    libarchive clang
```

* SLES (15 SP7, 16)
```bash
sudo zypper install -y unzip xz xz-devel libuuid-devel curl wget git make diffutils gcc13 gcc13-c++ \
    python cmake clang13 gawk gdbm-devel libbz2-devel libdb-4_8-devel libffi-devel libnsl-devel libopenssl-devel \
    libuuid-devel make ncurses-devel readline-devel sqlite3-devel tar tk-devel zlib-devel gzip

#switch to GCC 13
sudo update-alternatives --install /usr/bin/cc cc /usr/bin/gcc-13 40
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 40
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-13 40
sudo update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++-13 40
```

* Ubuntu (22.04, 24.04)
```bash
sudo apt-get update
sudo apt-get install -y unzip xz-utils uuid-dev curl wget git make python3 bzip2 tk-dev libghc-bzlib-dev gcc g++ cmake \
  clang pkg-config  
```

### 4.2. Download(or Install) required binaries(packages)

* Install Go 1.19.5, then use the following command to set the GO111MODULE environment variable to `auto`:
```bash
cd $SOURCE_ROOT
export GO_VERSION="1.19.5"
export GOROOT=$SOURCE_ROOT/go
wget -q https://golang.org/dl/go"$GO_VERSION".linux-s390x.tar.gz
sudo tar -xzf go"$GO_VERSION".linux-s390x.tar.gz
export PATH=$GOROOT/bin:$PATH
export CC=gcc
go env -w GO111MODULE=auto
go version
```

* Download NodeJS, Maven and ANTLR source for all distros.

```bash
cd $SOURCE_ROOT

export NODE_TAR=node-v16.17.1-linux-s390x.tar.xz
curl -s -S -L -O https://nodejs.org/dist/v16.17.1/${NODE_TAR}
tar xJf ${NODE_TAR}

export MAVEN_TAR=apache-maven-3.8.6-bin.tar.gz
curl -s -S -L -O https://archive.apache.org/dist/maven/maven-3/3.8.6/binaries/${MAVEN_TAR}
tar xzf ${MAVEN_TAR}

export ZIP=antlr4-4.13.2.zip
curl -s -S -L -o ${ZIP} https://github.com/antlr/antlr4/archive/4.13.2.zip
unzip -q ${ZIP}
```


### 4.3. Build ANTLR and the supported runtimes

* Set the PATH environment variable
```bash
export PATH=$SOURCE_ROOT/node-v16.17.1-linux-s390x/bin:$SOURCE_ROOT/apache-maven-3.8.6/bin:${PATH}
```  

* Build the ANTLR tool, then build the supported runtimes.

```bash
export MAVEN_OPTS="-Xmx1G"

cd $SOURCE_ROOT/antlr4-4.13.2
mvn install -DskipTests=true
cd runtime/Cpp
mkdir build && mkdir run
cd build
cmake -DWITH_LIBCXX=Off -DCMAKE_BUILD_TYPE=release ..
make -j 8
DESTDIR=$SOURCE_ROOT/antlr4-4.13.2/runtime/Cpp/run make install
```  
_**Note:** If multiple gcc versions are installed, DCMAKE_CXX_COMPILER and DCMAKE_C_COMPILER flags can be used in cmake command to give correct version path._   
_**Note:** ANTLR 4.13.2 runtimes supported for Linux on IBM Z are Java, Python, Go, NodeJS and C++._
  
## 5. Test (Optional)  
```bash
cd $SOURCE_ROOT/antlr4-4.13.2/runtime-testsuite
mvn -Dtest=java.** test
mvn -Dtest=python3.** test
sudo env "PATH=$PATH" "GOROOT=$GOROOT" mvn -Dtest=go.** test
mvn -Dtest=javascript.** test
mvn -Dtest=cpp.** test
```  

## References:
- http://www.antlr.org  
- https://github.com/antlr/antlr4/blob/master/doc/getting-started.md  
- https://github.com/antlr/antlr4/blob/master/doc/antlr-project-testing.md  
- https://github.com/antlr/antlr4/blob/master/doc/targets.md
