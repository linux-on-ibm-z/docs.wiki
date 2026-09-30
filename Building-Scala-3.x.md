# Building Scala

Below versions of Scala are available in respective distributions at the time of creation of these build instructions:

*   RHEL 8.10 has `2.10.6`
*   SLES 15 SP7 has `2.10.7`
*   Ubuntu (22.04, 24.04) have `2.11.12-5`

The instructions provided below specify the steps to build [Scala](https://www.scala-lang.org/) version 3.9.0 on Linux on IBM Z Systems for following distributions:

*   RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
*   SLES (15 SP7, 16)
*   Ubuntu (22.04, 24.04)

_**General Notes:**_ 	

*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions. This is a temporary writable directory anywhere you'd like to place it._


## 1. Build and Install Scala

#### 1.1. Install the build dependencies
```
export SOURCE_ROOT=/<source_root>/
```
*   RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)

        sudo yum install -y tar wget curl diffutils gcc make
 	
*   SLES (15 SP7, 16)
    
        sudo zypper install -y wget tar gzip curl gawk gcc make
	
*   Ubuntu (22.04, 24.04)
    
        sudo apt-get update
        sudo apt-get install -y tar wget curl gzip gcc make
        


#### 1.2. Install Java
*   With IBM Semeru Runtime
	* Download and install IBM Semeru Runtime (Java 17 or 21 or 25) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

*   With Eclipse Adoptium Temurin Runtime
	* Download and install Eclipse Adoptium Temurin Runtime (Java 17 or 21 or 25) from [here](https://adoptium.net/temurin/releases/?variant=openjdk17&jvmVariant=hotspot&os=linux&arch=s390x&package=jdk).

* With OpenJDK 17
  * RHEL (8.10, 9.6, 9.7, 9.8)
    ```bash
    sudo yum install -y java-17-openjdk-devel 
    ```
  * SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y java-17-openjdk-devel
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
    sudo zypper install -y java-21-openjdk-devel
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
    sudo zypper install -y java-25-openjdk-devel
    ```
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-25-jdk
    ```

_**Note:** At the time of creation of these build instructions, Scala 3.9.0 was verified with_
               _`OpenJDK 17.0.20.1+1, 21.0.12.1+1, 25.0.4.1+1`
               _`IBM Semeru Runtime Open Edition 17.0.20.10, 21.0.12.10, 25.0.4.10`_
               _`Eclipse Adoptium Temurin-17.0.20.1+1, 21.0.12.1+1, 25.0.4.1+1`_
          
         
#### 1.3. Set Environment Variables
      
```shell  
export JAVA_HOME=<Path to Java>
export PATH=$JAVA_HOME/bin:$PATH
``` 

#### 1.4. Download and Install Scala  

```shell
cd $SOURCE_ROOT
wget https://github.com/scala/scala3/releases/download/3.9.0/scala3-3.9.0.tar.gz
tar -xvf scala3-3.9.0.tar.gz
export PATH=$SOURCE_ROOT/scala3-3.9.0/bin:$PATH
```  

Check Scala version by using the following commands

```shell
scala version
scalac -version
```
```
Scala code runner version 1.16.0 (Scala CLI)
Scala version (default): 3.9.0 -- Copyright 2002-2026, LAMP/EPFL
Scala compiler version 3.9.0 -- Copyright 2002-2026, LAMP/EPFL
```

**Note:** For additional information on Getting Started with Scala, visit [here](https://docs.scala-lang.org/scala3/getting-started.html)


## References:    
- http://www.scala-lang.org/
- https://docs.scala-lang.org/scala3/book/taste-hello-world.html
