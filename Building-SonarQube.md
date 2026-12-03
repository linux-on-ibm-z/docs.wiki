# Building SonarQube

The instructions provided below specify the steps to run [SonarQube](https://docs.sonarsource.com/sonarqube/latest/) version 26.11.0 on Linux on IBM Z for the following distributions:

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
* SLES (15 SP7, 16)
* Ubuntu (22.04, 24.04)

### **_General Notes:_**
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build and Install SonarQube

### 1.1. Build using script

If you want to build SonarQube using manual steps, go to STEP 1.2.

Use the following commands to build SonarQube using the build script:

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/SonarQube/26.11.0/build_sonarqube.sh

# Build SonarQube
bash build_sonarqube.sh  # Provide -t option for executing build with tests, -j option to use Java from (Temurin_21, OpenJDK_21). If no -j specified, Temurin_21 will be installed
```

If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

### 1.2. Install dependencies

```bash
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/SonarQube/26.11.0/patch"
```

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
  ```bash
  sudo yum install -y wget git unzip tar which net-tools curl gzip patch make gcc gcc-c++ xz jq procps iproute
  ```

* SLES (15 SP7, 16)
  ```bash
  sudo zypper install -y git wget unzip tar which gzip xz net-tools curl patch make gcc gcc-c++ jq procps gawk iproute2 findutils
  ```

* Ubuntu (22.04, 24.04)
  ```bash
  sudo apt-get update
  sudo apt-get install -y wget git unzip tar net-tools xz-utils curl gzip patch locales make gcc g++ jq procps iproute2 ca-certificates
  sudo locale-gen en_US.UTF-8
  ```

### 1.3. Install Java

* With Eclipse Adoptium Temurin Runtime
  * Download and install Eclipse Adoptium Temurin Runtime (Java 21) from [here](https://adoptium.net/temurin/releases/?version=21).

* With OpenJDK 21
  * RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
    ```bash
    sudo yum install -y java-21-openjdk-devel
    export JAVA_HOME=/usr/lib/jvm/java-21-openjdk
    export PATH=$JAVA_HOME/bin:$PATH
    ```
  * SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y java-21-openjdk-devel
    ```
  * Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-21-jdk
    ```

_**Note:**_
* _Environment variable JAVA_HOME and PATH needs to be updated for the installed Java version._
* _At the time of creating these build instructions, SonarQube was verified with: Eclipse Adoptium Temurin Runtime (`build jdk-21.0.13+9`)._
* _SonarQube supports Temurin 21 and OpenJDK 21. However, Elasticsearch must be built using Temurin 21._

## 2. Build Elasticsearch
The Elasticsearch component bundled with SonarQube is not compatible with the s390x architecture. Therefore, it is necessary to build Elasticsearch from source for s390x and replace the pre-packaged binary to ensure proper functionality.

_**Note:**_
Elasticsearch 9.4.7 is built using Temurin 21.

```bash
cd $SOURCE_ROOT
export LANG="en_US.UTF-8"
export ES_JAVA_HOME=$JAVA_HOME


# Install Zstd
cd $SOURCE_ROOT
wget -q https://github.com/facebook/zstd/archive/refs/tags/v1.5.7.tar.gz
tar -xzf v1.5.7.tar.gz
cd zstd-1.5.7
make -j$(nproc) lib
make DESTDIR=$(pwd)/_build install

# Clone and build Elasticsearch
cd $SOURCE_ROOT
git clone -b v9.4.7 https://github.com/elastic/elasticsearch.git
cd elasticsearch

curl -sSL $PATCH_URL/elasticsearch.patch | git apply -

# Create s390x distribution directories
mkdir -p $SOURCE_ROOT/elasticsearch/distribution/packages/s390x-rpm/
mkdir -p $SOURCE_ROOT/elasticsearch/distribution/packages/s390x-deb/
mkdir -p $SOURCE_ROOT/elasticsearch/distribution/archives/linux-s390x-tar/
mkdir -p $SOURCE_ROOT/elasticsearch/distribution/docker/docker-s390x-export/

touch $SOURCE_ROOT/elasticsearch/distribution/packages/s390x-rpm/build.gradle
touch $SOURCE_ROOT/elasticsearch/distribution/packages/s390x-deb/build.gradle
touch $SOURCE_ROOT/elasticsearch/distribution/archives/linux-s390x-tar/build.gradle
touch $SOURCE_ROOT/elasticsearch/distribution/docker/docker-s390x-export/build.gradle

# Build Elasticsearch
export ES9_OPTS="-x :libs:entitlement:compileMain25Java -x :libs:entitlement:compileMain26Java -x :libs:entitlement:compileMain27Java -x :libs:entitlement:qa:entitlement-test-plugin:compileMain25Java -x :libs:entitlement:qa:entitlement-test-plugin:compileMain26Java -x :libs:native:compileMain22Java"
./gradlew :distribution:archives:linux-s390x-tar:assemble $ES9_OPTS --max-workers=2 --parallel --console=plain

# Save the artifact path
export elasticsearch=$(pwd)/distribution/archives/linux-s390x-tar/build/distributions/elasticsearch-9.4.7-SNAPSHOT-linux-s390x.tar.gz

# Verify artifact
ls -l $elasticsearch
```

## 3. Download and Extract SonarQube and SonarScanner CLI
```bash
cd $SOURCE_ROOT
wget -q https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-26.11.0.134175.zip
unzip -q sonarqube-26.11.0.134175.zip

wget -q https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-8.2.0.6438-linux-x64.zip
unzip -q sonar-scanner-cli-8.2.0.6438-linux-x64.zip
```


## 4. Replace Elasticsearch in SonarQube Package
```bash
rm -f "$SOURCE_ROOT/sonarqube-26.11.0.134175/bin/elasticsearch"
rm -rf "$SOURCE_ROOT/sonarqube-26.11.0.134175/elasticsearch/"*
tar -xzf "$elasticsearch" -C "$SOURCE_ROOT/sonarqube-26.11.0.134175/elasticsearch" --strip-components 1

# Extract exclusion list from build.gradle
curl -sSfL "https://raw.githubusercontent.com/SonarSource/sonarqube/26.11.0.134175/sonar-application/build.gradle" -o sonar-application.build.gradle
grep -E "^\s+exclude '\*\*/(modules|bin|jdk)/" sonar-application.build.gradle | sed -E "s/^\s+exclude '\*\*\///; s/'.*//; s/\/\*\*$//" | sort -u > es_remove_list.txt
while read -r p; do rm -rf "$SOURCE_ROOT/sonarqube-26.11.0.134175/elasticsearch/$p"; done < es_remove_list.txt
cp "$SOURCE_ROOT/sonarqube-26.11.0.134175/elasticsearch/bin/elasticsearch" "$SOURCE_ROOT/sonarqube-26.11.0.134175/bin/"
```

## 5. Run SonarQube (Optional)
```bash
# Setup user permissions (SonarQube must not be run as root)
if [[ -z "$(cut -d: -f1 /etc/group | grep -w sonarqube)" ]]; then
    sudo groupadd sonarqube
fi
sudo usermod -aG sonarqube $(whoami)

sudo chown $(whoami):sonarqube -R "$SOURCE_ROOT/sonarqube-26.11.0.134175"
# Copy s390x zstd library
mkdir -p "$SOURCE_ROOT/sonarqube-26.11.0.134175/elasticsearch/lib/platform/linux-s390x"
cp "$SOURCE_ROOT/zstd-1.5.7/lib/libzstd.so" "$SOURCE_ROOT/sonarqube-26.11.0.134175/elasticsearch/lib/platform/linux-s390x/"
export PATH=$PATH:$SOURCE_ROOT/sonarqube-26.11.0.134175/bin/linux-x86-64
export SONAR_JAVA_PATH=$JAVA_HOME/bin/java

sonar.sh start
echo "Use \`sonar.sh stop\` to stop SonarQube."
```

_**Note:**_ SonarQube cannot be run as root on Unix-based systems, so create a dedicated user account to use for SonarQube if necessary which has standard permission rights, hence we have changed the owner in the above step. Click [here](https://docs.sonarsource.com/sonarqube-server/server-installation/pre-installation/unix) to know more about configuration.

## 6. Run example scans for JavaScript, Python, PHP and more (Optional)

Configure SonarScanner CLI to use the system Java runtime:
```bash
sed -i 's/use_embedded_jre=true/use_embedded_jre=false/g' $SOURCE_ROOT/sonar-scanner-8.2.0.6438-linux-x64/bin/sonar-scanner
echo 'sonar.host.url=http://localhost:9000' >> "$SOURCE_ROOT"/sonar-scanner-8.2.0.6438-linux-x64/conf/sonar-scanner.properties
echo 'sonar.scanner.skipJreProvisioning=true' >> "$SOURCE_ROOT"/sonar-scanner-8.2.0.6438-linux-x64/conf/sonar-scanner.properties
```


Clone scanning examples and generate an authentication token:
```bash
cd $SOURCE_ROOT
git clone https://github.com/SonarSource/sonar-scanning-examples.git
SONAR_TOKEN=$(curl -s -u admin:admin -X POST "http://localhost:9000/api/user_tokens/generate" -d "name=my-token-$(date +%s)" | jq -r .token)
```

To run a scan for Python, you can do:
```bash
cd $SOURCE_ROOT/sonar-scanning-examples/sonar-scanner/src/python
grep -q "^sonar.sources=\." sonar-project.properties 2>/dev/null || sed -i '6isonar.sources=.' sonar-project.properties
grep -q "sonar.exclusions=tests" sonar-project.properties 2>/dev/null || sed -i '7isonar.exclusions=tests/**' sonar-project.properties
$SOURCE_ROOT/sonar-scanner-8.2.0.6438-linux-x64/bin/sonar-scanner -Dsonar.projectKey=myproject-py -Dsonar.sources=. -Dsonar.token=$SONAR_TOKEN
```

View analysis results in browser at `http://<HOST_IP>:9000/`.

_**Note:**_
* _You can run scanner for JavaScript, PHP in the same way as above. Just make sure you are in the appropriate base directory of the project you are testing._
* _`nodejs` is required to run scanner for JavaScript. Download Node.js from [here](https://nodejs.org/en/download/current/). (At the time of creating these build instructions, nodejs v24.22.1 was verified)_

## References:
- https://docs.sonarsource.com/sonarqube/latest/
- https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/scanners/sonarscanner/
- https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/scanners/sonarscanner-for-gradle/
- https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/languages/javascript-typescript-css/
- https://github.com/linux-on-ibm-z/docs/wiki/Building-Elasticsearch
