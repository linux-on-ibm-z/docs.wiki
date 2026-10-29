# Building XMLSec

Below versions of XMLSec are available in respective distributions:

*    RHEL 8.10 has `1.2.25`
*    RHEL (9.6, 9.8) have `1.2.29`
*    RHEL (10.0, 10.2) have `1.2.39`
*    SLES 15 SP7 has `1.2.37`
*    SLES 16 has `1.2.41`
*    Ubuntu 22.04 has `1.2.33`
*    Ubuntu 24.04 has `1.3.7`

The instructions provided below specify the steps to build [XMLSec](https://www.aleksey.com/xmlsec/) version 1.3.13 on Linux on IBM Z for following distributions:

*    RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
*    SLES (15 SP7, 16)
*    Ubuntu (22.04, 24.04)

_**General Notes:**_

 * _When following the steps below please use a standard permission user unless otherwise specified._
 * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_
## Build XMLSec
### Step 1: Build using script
If you want to build XMLSec using manual steps, go to Step 2.
Use the following commands to build XMLSec using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/XMLSec). Please make sure you have wget installed.
```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/XMLSec/1.3.13/build_xmlsec.sh
# Build XMLSec
bash build_xmlsec.sh   [Provide -t option for executing build with tests]
```
In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Build and Install XMLSec

#### 2.1. Install dependencies

*   RHEL (8.10)
    ```shell
    sudo yum install -y git make libtool libxslt-devel libtool-ltdl-devel diffutils openssl-devel wget tar texinfo gettext python2-devel 
    ```
    
*   RHEL (9.6, 9.8, 10.0, 10.2)
    ```shell
    sudo yum install -y git make libtool libxslt-devel libtool-ltdl-devel diffutils tar wget perl-CPAN
    ```
    
*   SLES 15 SP7
    ```shell
    sudo zypper install -y git-core gcc make libtool libxslt-devel libopenssl-devel gawk libxmlsec1-openssl1
    ```

*   SLES 16
    ```shell
    sudo zypper install -y diffutils git-core gcc make libtool libxslt-devel libopenssl-devel gawk libxmlsec1-openssl1
    ```

*  Ubuntu (22.04, 24.04)
   ``shell
   sudo apt-get update
   sudo apt-get install -y git make libtool libxslt1-dev autoconf libssl-dev libtool-bin pkg-config libxmlsec1-openssl
   ```

#### 2.2. Set the ACLOCAL_PATH and PKG_CONFIG_PATH(Only for RHEL 8.x)
   ```
   export ACLOCAL_PATH=/usr/share/aclocal
   export PKG_CONFIG_PATH=/usr/lib64/pkgconfig
   ```
#### 2.3. Build and install automake and libxml2 from source(Only for RHEL 8.x)

   ```shell
   cd $SOURCE_ROOT
   git clone https://github.com/autotools-mirror/automake.git
   cd automake
   git checkout v1.16.5
   ./bootstrap
   ./configure
   make
   sudo make install
   automake --version

   cd $SOURCE_ROOT
   git clone https://github.com/GNOME/libxml2.git
   cd libxml2/
   git checkout v2.10.4
   ./autogen.sh
   make
   sudo make install 
   xml2-config --version
   ```
   
#### 2.4. Build and install OpenSSL from source(Only for RHEL 9.x, RHEL 10.x and Ubuntu 22.04)
   ```shell
   OPENSSL_VERSION="3.5.0"
   cd $SOURCE_ROOT
   wget -q "https://github.com/openssl/openssl/releases/download/openssl-${OPENSSL_VERSION}/openssl-${OPENSSL_VERSION}.tar.gz"
   tar -xzf "openssl-${OPENSSL_VERSION}.tar.gz"
   cd "openssl-${OPENSSL_VERSION}"
   ./config --prefix=/usr/local --openssldir=/usr/local
   make
   sudo make install

   export LDFLAGS="-L/usr/local/lib/ -L/usr/local/lib64/"
   export LD_LIBRARY_PATH=/usr/local/lib/:/usr/local/lib64/:/usr/lib/:/usr/lib64/${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
   export CPPFLAGS="-I/usr/local/include/ -I/usr/local/include/openssl"
   openssl version
   ```

#### 2.5. Get the source code
   ```shell
   cd $SOURCE_ROOT
   export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
   git clone https://github.com/lsh123/xmlsec.git
   cd xmlsec
   git checkout xmlsec_1_3_13
   ```
#### 2.6. Generate and then run the configuration
   ```shell
   ./autogen.sh
   ```
   
#### 2.7. Build and (_optionally_) test
   ```shell
   make
   make check
   ```
   
#### 2.8. Install XMLSec and verify the installation
   ```shell
   sudo make install
   xmlsec1 --version
   xmlsec1-config --version
   ```
   
### References:
- https://www.aleksey.com/xmlsec/ 
- https://github.com/lsh123/xmlsec
