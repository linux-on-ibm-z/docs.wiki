# Building Zabbix server

Below versions of [Zabbix](https://www.zabbix.com/) server are available in respective distributions at the time of creation of these build instructions:

*   RHEL 8.10 has `7.0.31`
*   RHEL (9.6, 9.8, 10.0, 10.2) have `7.0.32`
*   SLES 15 SP7 has `6.0.33`
*   SLES 16 has `6.0.36`
*   Ubuntu 22.04 has `5.0.17`

**Note:** Ubuntu 24.04 does not provide a `zabbix-server` package in its default repositories at the time of creation of these build instructions.

The instructions provided below specify the steps to build Zabbix server version 8.0.0 on Linux on IBM Z for following distributions:
*    RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
*    SLES (15 SP7, 16)
*    Ubuntu (22.04, 24.04)

### **_General Notes:_**

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build using script

If you want to build Zabbix server using manual steps, go to STEP 2.

Use the following commands to build Zabbix server using the [build script](https://github.com/linux-on-ibm-z/scripts/tree/master/Zabbix/8.0.0). Please make sure you have `wget` installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Zabbix/8.0.0/build_zabbixserver.sh

# Build Zabbix server
bash build_zabbixserver.sh
```

## 2. Install dependencies

  ```bash
  export SOURCE_ROOT=/<source_root>/
  export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Zabbix/8.0.0/patch"
  cd $SOURCE_ROOT
  ```

### 2.1. Install Basic Dependencies
* RHEL 8.10

    Install epel from [here](https://www.redhat.com/en/blog/install-epel-linux) and add mariaDB repo from [here](https://mariadb.com/docs/server/server-management/install-and-upgrade-mariadb/mariadb-package-repository-setup-and-usage)
    ```bash
    export LC_CTYPE="en_US.UTF-8"
    sudo yum install -y autoconf libtool cmake openssl-devel libcurl libcurl-devel libxml2 libxml2-devel readline  \
      libzip-devel libzip nginx openssl pkgconf zlib-devel bzip2 sqlite-libs sqlite-devel oniguruma oniguruma-devel libpq-devel \
      gcc-toolset-10-gcc gcc-toolset-10-gcc-c++ binutils  initscripts httpd tar wget curl vim pcre \
      pcre-devel pcre2-devel make net-snmp net-snmp-devel httpd-devel git libxml2-devel libjpeg-devel libpng-devel freetype \
      freetype-devel openldap openldap-devel libevent-devel libyaml-devel perl-IPC-Run3 bzip2-devel curl-devel enchant-devel \
      gmp-devel krb5-devel postgresql-devel aspell-devel cyrus-sasl-devel libXpm-devel libxslt-devel recode-devel readline-devel \
      gdbm-devel php-fpm libdb-devel automake patch pkgconfig perl-YAML-LibYAML perl-Path-Tiny ncurses-devel boost-devel check-devel \
      perl-Test-Simple perl-Time-HiRes  pam-devel hostname unixODBC-devel bison aspell MariaDB-server MariaDB-client mysql-devel    
    sudo yum groupinstall -y 'Development Tools'
    ```

* RHEL (9.6, 9.8)

    Install epel from [here](https://www.redhat.com/en/blog/install-epel-linux)

    ```bash
    sudo yum install -y yum-utils
    sudo yum-config-manager --enable codeready-builder-for-rhel-9-s390x-rpms
    sudo dnf install -y initscripts httpd tar wget curl vim gcc make net-snmp net-snmp-devel php-mysqlnd mysql-libs git \
        php libcurl-devel libxml2-devel php-xml php-gd php-bcmath php-mbstring php-ldap php-json libevent-devel unixODBC-devel \
        pcre-devel pcre2-devel policycoreutils-python-utils automake pkgconfig libcmocka-devel libyaml-devel perl-YAML-LibYAML \
        libpath_utils-devel perl-IPC-Run3 perl-Path-Tiny mariadb mariadb-server mysql-devel perl-Time-HiRes
    sudo yum groupinstall -y 'Development Tools'
    ```

* RHEL (10.0, 10.2)

    Install epel from [here](https://www.redhat.com/en/blog/install-epel-linux)
  
    ```bash
    sudo yum install -y yum-utils
    sudo yum-config-manager --enable codeready-builder-for-rhel-10-s390x-rpms
    sudo dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm
    sudo dnf install -y initscripts httpd tar wget curl vim gcc make net-snmp net-snmp-devel php-mysqlnd git \
        php libcurl-devel libxml2-devel php-xml php-gd php-bcmath php-mbstring php-ldap php-json libevent-devel unixODBC-devel \
         pcre2-devel policycoreutils-python-utils automake pkgconfig libcmocka-devel libyaml-devel perl-YAML-LibYAML \
        libpath_utils-devel perl-IPC-Run3 perl-Path-Tiny mariadb mariadb-server mysql8.4-devel mysql8.4-libs perl-Time-HiRes --allowerasing --nobest --skip-broken
    sudo yum groupinstall -y 'Development Tools'
    ```

* SLES 15 SP7

    ```bash
    sudo zypper install -y wget tar curl vim gcc make net-snmp net-snmp-devel net-tools git apache2 apache2-devel mariadb \
        libmariadbd-devel apache2-mod_php8 php8 php8-mysql php8-xmlreader php8-xmlwriter php8-gd php8-bcmath php8-mbstring \
        php8-ctype php8-sockets php8-gettext libcurl-devel libxml2-2 libxml2-devel openldap2-devel php8-ldap unixODBC-devel \
        libevent-devel pcre-devel pcre2-devel awk gzip automake cmake libyaml-devel perl-YAML-LibYAML perl-Path-Tiny perl-IPC-Run3 \
        glibc-locale patch
    export LC_CTYPE="en_US.UTF-8"
    ```

* SLES 16

    ```bash
    sudo zypper install -y wget tar curl vim gcc make net-snmp net-snmp-devel net-tools git apache2 apache2-devel mariadb \
        libmariadbd-devel apache2-mod_php8 php8 php8-mysql php8-xmlreader php8-xmlwriter php8-gd php8-bcmath php8-mbstring \
        php8-ctype php8-sockets php8-gettext libcurl-devel libxml2-2 libxml2-devel openldap2_6-devel php8-ldap unixODBC-devel \
        libevent-devel pcre-devel pcre2-devel awk gzip automake cmake libyaml-devel perl-YAML-LibYAML perl-Path-Tiny perl-IPC-Run3 \
        glibc-locale glibc-gconv-modules-extra patch
    export LC_CTYPE="en_US.UTF-8"
    ```

* Ubuntu 22.04

    ```bash
    sudo apt-get update
    sudo apt-get -y install wget curl vim gcc make pkg-config snmp snmptrapd ceph locales libmariadbd-dev libxml2-dev \
        libsnmp-dev libcurl4 libcurl4-openssl-dev git apache2 php php-mysql libapache2-mod-php mysql-server php8.1-xml php8.1-gd \
        php-bcmath php-mbstring php8.1-ldap libevent-dev libpcre3-dev libpcre2-dev automake pkg-config libcmocka-dev unixodbc-dev \
        libyaml-dev libyaml-libyaml-perl libpath-tiny-perl libipc-run3-perl build-essential
    ```

* Ubuntu 24.04

    ```bash
    sudo apt-get update
    sudo apt-get -y install wget curl vim gcc make pkg-config snmp snmptrapd ceph locales libmariadbd-dev libxml2-dev libsnmp-dev \
        libcurl4 libcurl4-openssl-dev git apache2 php php-mysql libapache2-mod-php mysql-server php8.3-xml php8.3-gd php-bcmath \
        php-mbstring php8.3-ldap libevent-dev libpcre3-dev libpcre2-dev automake pkg-config libcmocka-dev unixodbc-dev \
        libyaml-dev libyaml-libyaml-perl libpath-tiny-perl libipc-run3-perl build-essential
    ```

### 2.2. Set locale (Ubuntu Only)

```bash
sudo locale-gen en_US en_US.UTF-8
sudo dpkg-reconfigure -f noninteractive locales  
export LANG='en_US.UTF-8'
export LANGUAGE='en_US.UTF-8'
```

### 2.3.  Build and install cmocka (RHEL 8.x, SLES 15.x and SLES 16.x)

```bash
cd "$SOURCE_ROOT"
git clone -b cmocka-1.1.7 https://gitlab.com/cmocka/cmocka.git
cd cmocka
mkdir -p build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr ..
sudo make install
``` 

## 3. Download and install Zabbix server

 * Create a `zabbix` user required to start Zabbix server daemon

    * RHEL and SLES
      ```bash
      sudo groupadd --system zabbix
      sudo useradd --system -g zabbix -d /usr/lib/zabbix -s /sbin/nologin -c "Zabbix Monitoring System" zabbix
      ```

    * Ubuntu
      ```bash
      sudo addgroup --system --quiet zabbix
      sudo adduser --quiet --system --disabled-login --ingroup zabbix --home /var/lib/zabbix --no-create-home zabbix
      ```

 * Download Zabbix server

    ```bash
    cd $SOURCE_ROOT
    git clone --branch 8.0.0 --depth 1 https://github.com/zabbix/zabbix.git zabbix-7.0.31
    cd zabbix-8.0.0
    curl -sSL "$PATCH_URL/zabbix.patch" -o "$SOURCE_DIR/zabbix.patch"
    patch -p1 < zabbix.patch
    export CFLAGS="-std=gnu99"
    # Required for RHEL 9.x and RHEL 10.x
    export LDFLAGS="-L/usr/lib64/mysql"
    ./bootstrap.sh tests
    ```

 * Build and install Zabbix server

    ```bash
    cd $SOURCE_ROOT/zabbix-8.0.0
    ./configure --enable-server --enable-agent --enable-proxy --with-mysql --with-unixodbc --enable-ipv6 --with-net-snmp --with-libcurl --with-libxml2 --with-libpcre2
    
    # automake 1.15.1 does not expand $(top_srcdir) when creating dependency files (Only for SLES 15 SP7)
    grep -rhoE '^include \$\(top_srcdir\)/[^ ]+\.Po$' --include=Makefile tests src | sort -u | \
      sed -e 's#^include \$(top_srcdir)/##' -e 's#\$(DEPDIR)#.deps#' | while read -r depfile; do
      mkdir -p "$(dirname "$depfile")"
      [ -f "$depfile" ] || echo "# dummy" > "$depfile"
    done
  
    make -j$(nproc)
    make dbschema -j$(nproc)
    sudo make install
    ```

 * Run Tests (optional)
    ```bash
    cd $SOURCE_ROOT/zabbix-8.0.0
    TZ=Europe/Riga make tests
    ```

_**Note:** The test suite must be executed using the `Europe/Riga` time zone because some `macro_functions` test cases depend on this time zone. On SLES 16, install `glibc-gconv-modules-extra` to provide the SHIFT_JIS conversion module required by the `convert_to_utf8` test suite._

## 4. Start Zabbix server (Optional)
Follow the official guide given [here](https://www.zabbix.com/documentation/7.0/en/manual/concepts/server) to verify the installation.

## References:
- https://www.zabbix.com/documentation/7.0/manual/installation
