# Building Apache Geode

### **_General Notes:_**

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Apache Geode binaries are available and can be downloaded from [here](https://geode.apache.org/releases/). To use these binaries, Java needs to be installed on mentioned distributions.

_**Note:** Apache Geode(v2.0.3) was verified at the time of creation of these instructions._

## 1. Install Prerequisites

```bash
export SOURCE_ROOT=/<source_root>/
```

* RHEL (8.10, 9.6, 9.7, 9.8)

  ```bash
  sudo yum install -y wget unzip tar java-17-openjdk-devel
  ```

* RHEL (10.0, 10.1, 10.2)

  ```bash
  sudo yum install -y wget unzip tar java-21-openjdk-devel
  ```

* SLES (15 SP7, 16)

  ```bash
  sudo zypper install -y wget unzip which tar gzip java-17-openjdk-devel
  ```

* Ubuntu (22.04, 24.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y wget unzip tar openjdk-17-jdk
  ```

## 2. Set Environment Variables

```bash
export JAVA_HOME=<path to java>
export PATH=$JAVA_HOME/bin:$PATH
```

## 3. Start a locator, server and create a region 

Extract binary tar to `/<source_root>/` and follow steps given below

```bash
export PATH=$SOURCE_ROOT/<apache_geode_binary_directory>/bin:$PATH
```

* Check installed Apache Geode version

  ```bash
  gfsh version
  ```

* To start locator and server, run following commands :

  ```bash
  gfsh
  gfsh> start locator
  gfsh> start server
  ```

* Create a region

  ```bash
  gfsh> create region --name=hello --type=REPLICATE
  ```

## 4. Verification (Optional)

Write a client application using gradle in different terminal.

* Install Gradle

  ```bash
  export SOURCE_ROOT=/<source_root>/
  export GRADLE_VERSION="9.4.1" # only for rhel-10.x
  export GRADLE_VERSION="7.3.3" # except for rhel-10.x
  cd $SOURCE_ROOT
  wget https://services.gradle.org/distributions/gradle-$GRADLE_VERSION-bin.zip
  unzip -q gradle-$GRADLE_VERSION-bin.zip
  export JAVA_HOME=<path to java>
  export PATH=$JAVA_HOME/bin:$PATH:$SOURCE_ROOT/gradle-$GRADLE_VERSION/bin
  ```

* Create `$SOURCE_ROOT/build.gradle` file with following contents

  ```gradle
  apply plugin: 'java'
  apply plugin: 'application'
  application {
    mainClass = 'HelloWorld'
  }
  repositories { 
      mavenCentral()  
  }
  dependencies {
      implementation 'org.apache.geode:geode-core:2.0.3'    
      implementation 'org.apache.logging.log4j:log4j-api:2.25.3'
      implementation 'org.apache.logging.log4j:log4j-slf4j-impl:2.25.3'
      implementation 'org.apache.logging.log4j:log4j-core:2.25.3'
  }
  ```

* Create directory `$SOURCE_ROOT/src/main/java` and create a file at `$SOURCE_ROOT/src/main/java/HelloWorld.java` with following contents 

  ```java
  import java.util.Map;
  import org.apache.geode.cache.Region;
  import org.apache.geode.cache.client.*;

  public class HelloWorld {
    public static void main(String[] args) throws Exception {
      ClientCache cache = new ClientCacheFactory()
        .addPoolLocator("localhost", 10334)
        .create();
      Region<String, String> region = cache
        .<String, String>createClientRegionFactory(ClientRegionShortcut.CACHING_PROXY)
        .create("hello");

      region.put("1", "Hello");
      region.put("2", "World");

      for (Map.Entry<String, String>  entry : region.entrySet()) {
        System.out.format("key = %s, value = %s\n", entry.getKey(), entry.getValue());
      }
      cache.close();
    }
  }
  ```

* Build and run the HelloWorld example:

  ```bash
  gradle run
  ```

  Gradle build is successful as the application will connect to the running cluster, create a local cache, put data in the cache, and print the cached data to the console:

  ```bash
  key = 1, value = Hello
  key = 2, value = World
  ```

* Shutdown the Geode server and locator in earlier terminal:

  ```bash
  gfsh> shutdown --include-locators=true
  ```

## References:
- https://geode.apache.org
- https://github.com/apache/geode/blob/rel/v2.0.3/README.md
