# Building PHP

Below versions of PHP are available in respective distributions at the time of creation of these build instructions:

- RHEL 8.10 has `7.2.24`
- RHEL (9.6, 9.8) have `8.0.30`
- RHEL (10.0, 10.2) have `8.3.36`
- SLES 15 SP7 has `8.3.36`
- SLES 16 has `8.4.26`
- Ubuntu 22.04 has `8.1.2`
- Ubuntu 24.04 has `8.3.6`

The instructions provided below specify the steps to build [PHP](https://www.php.net/) version 8.5.12 on Linux on IBM Z for the following distributions:

- RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
- SLES (15 SP7, 16)
- Ubuntu (22.04, 24.04)

_**General Notes:**_

- _When following the steps below please use a standard permission user unless otherwise specified._
- _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build using script

If you want to build PHP using manual steps, go to STEP 2.

Use the following commands to build PHP using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/PHP). Please make sure you have wget installed.

```
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/PHP/8.5.12/build_php.sh

# Build PHP
bash build_php.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, PHP is installed. Proceed to Step 5 to verify installation. In case of error, check `logs` for more details or go to Step 2 to follow manual build steps.

## 2. Install prerequisites

```bash
export SOURCE_ROOT=/<source_root>/
PACKAGE_NAME="PHP"
PACKAGE_VERSION="8.5.12"
PHP_URL="https://www.php.net/distributions/php-$PACKAGE_VERSION.tar.gz"
```

### 2.1. Install the system dependencies

- RHEL 8.10

  ```bash
  sudo yum install -y autoconf curl libtool libcurl libcurl-devel libxml2 libxml2-devel readline readline-devel libzip-devel libzip nginx pkgconf zlib-devel sqlite-libs sqlite-devel oniguruma oniguruma-devel libpq-devel git tar make binutils gcc-toolset-13-gcc gcc-toolset-13-gcc-c++ bzip2 wget glibc-langpack-en perl-IPC-Cmd perl-Test-Simple perl-bignum perl-Math-BigInt diffutils perl-Pod-Html perl-Time-Piece
  ```

- RHEL (9.6, 9.8, 10.0, 10.2)

  ```bash
  sudo yum install -y autoconf libtool openssl-devel libcurl-devel libxml2 libxml2-devel readline readline-devel libzip-devel libzip nginx openssl pkgconf zlib-devel sqlite-libs sqlite-devel oniguruma oniguruma-devel libpq-devel git tar make binutils bzip2 gcc gcc-c++ wget glibc-gconv-extra glibc-locale-source
  ```

- RHEL (10.0, 10.2)

  ```bash
  sudo yum swap -y libcurl-minimal libcurl
  ```

- SLES 15 SP7

  ```bash
  sudo zypper install -y autoconf curl libtool libxml2-devel readline-devel libcurl4 libcurl-devel openssl libzip-devel pkg-config oniguruma-devel git tar sqlite3-devel zlib-devel gcc13 gcc-c++ libzip5 postgresql17 nginx postgresql17-server-devel bzip2 make gzip gawk gmp-devel mpfr-devel mpc-devel wget findutils libreadline7
  export CC=/usr/bin/gcc-13
  export CXX=/usr/bin/g++
  ```

- SLES 16

  ```bash
  sudo zypper install -y autoconf curl libtool libxml2-devel readline-devel libcurl4 libcurl-devel openssl libzip-devel pkg-config oniguruma-devel git tar sqlite3-devel zlib-devel gcc13 gcc-c++ libzip5 postgresql17 nginx postgresql17-server-devel bzip2 make gzip gawk gmp-devel mpfr-devel mpc-devel wget findutils glibc-gconv-modules-extra
  export CC=/usr/bin/gcc-13
  export CXX=/usr/bin/g++
  ```

- Ubuntu (22.04, 24.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y locales language-pack-de autoconf build-essential curl libtool libssl-dev libcurl4-openssl-dev libxml2-dev libreadline8 libreadline-dev libzip-dev nginx openssl pkg-config zlib1g-dev libsqlite3-dev libonig-dev libpq-dev gcc g++ git tar gcc make bzip2 wget
  ```

- Install OpenSSL 3.5.9 (Only for RHEL 8.10)

  ```bash
   DEPS_PREFIX=/opt/php-deps
   VERSION_OSSL=3.5.9
   cd $SOURCE_ROOT
   wget https://github.com/openssl/openssl/releases/download/openssl-$VERSION_OSSL/openssl-$VERSION_OSSL.tar.gz
   tar -xzf openssl-$VERSION_OSSL.tar.gz
   cd openssl-$VERSION_OSSL
   ./config --prefix=$DEPS_PREFIX --openssldir=$DEPS_PREFIX/ssl --libdir=lib -Wl,-rpath,$DEPS_PREFIX/lib
   make -j$(nproc)
   sudo make install
   sudo ln -sf /etc/pki/tls/certs/ca-bundle.crt $DEPS_PREFIX/ssl/cert.pem
   $DEPS_PREFIX/bin/openssl version
  ```

- Install SQLite 3.54.0 (Only for RHEL 8.10)

  ```bash
   DEPS_PREFIX=/opt/php-deps
   VERSION_SQLITE=3540000
   cd $SOURCE_ROOT
   wget -q https://www.sqlite.org/2026/sqlite-autoconf-$VERSION_SQLITE.tar.gz
   tar -xzf sqlite-autoconf-$VERSION_SQLITE.tar.gz
   cd sqlite-autoconf-$VERSION_SQLITE
   ./configure --prefix=$DEPS_PREFIX --disable-static
   make -j$(nproc)
   sudo make install
   $DEPS_PREFIX/bin/sqlite3 --version
   export PKG_CONFIG_PATH=$DEPS_PREFIX/lib/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}
   export LDFLAGS="-Wl,-rpath,$DEPS_PREFIX/lib${LDFLAGS:+ $LDFLAGS}"
  ```
### 2.2. Set up GCC

  - RHEL 8.10:
    ```bash
    source /opt/rh/gcc-toolset-13/enable
    ```

### 2.3. Set up other environment variables:

- Only on SLES:

  ```bash
  export LANG=en_US.UTF-8
  export LC_ALL=en_US.UTF-8
  export PREFIX=/usr/local
  export PATH=$PREFIX/bin${PATH:+:$PATH}
  [ -f /usr/bin/pg_config ] || sudo ln -s /usr/lib/postgresql17/bin/pg_config /usr/bin/pg_config
  PKG_CONFIG_PATH=$PREFIX/lib/pkgconfig:$PREFIX/lib64/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}
  export PKG_CONFIG_PATH
  LD_LIBRARY_PATH=$PREFIX/lib:$PREFIX/lib64${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}
  export LD_LIBRARY_PATH
  LD_RUN_PATH=$PREFIX/lib:$PREFIX/lib64${LD_RUN_PATH:+:$LD_RUN_PATH}
  export LD_RUN_PATH
  ```

- Only on RHEL and Ubuntu:

  ```bash
  export PREFIX=/usr/local
  export PATH=$PREFIX/bin${PATH:+:$PATH}
  ```

- Only on RHEL 8.10:

  ```bash
  export ac_cv_have_decl_UFFDIO_WRITEPROTECT_MODE_WP=no
  ```

## 3. Build PHP

- Get the source code

    ```bash
    cd "$SOURCE_ROOT"
    wget -qO- $PHP_URL | tar xzf -
    ```

- Configure and build
  ```bash
  cd "$SOURCE_ROOT/php-$PACKAGE_VERSION"
  ./configure --prefix=$PREFIX \
      --without-pcre-jit --without-pear \
      --enable-mysqlnd --with-pdo-mysql \
      --with-pdo-pgsql=/usr/bin/pg_config \
      --enable-bcmath --enable-fpm --enable-mbstring \
      --enable-phpdbg --enable-shmop \
      --enable-sockets --enable-sysvmsg \
      --enable-sysvsem --enable-sysvshm \
      --with-zlib --with-curl --with-openssl \
      --enable-pcntl --with-readline
  make -j$(nproc)
  ```

## 4. Install PHP

```bash
cd "$SOURCE_ROOT/php-$PACKAGE_VERSION"
sudo make install
sudo cp php.ini-development $PREFIX/lib/
```

## 5. Verify installation (Optional)

```bash
/usr/local/bin/php -v
```

## 6. Run test cases (Optional)

- Run tests (on all distros):
    ```bash
    export DFLTCC=0
    cd "$SOURCE_ROOT/php-$PACKAGE_VERSION"
    export TEST_PHP_ARGS="-j$(nproc)"
    make TEST_PHP_ARGS="$TEST_PHP_ARGS" test
    ```

- _Following Test Case will fail on both s390x and intel:_


  - RHEL (9.x, 10.x), SLES (15 SP7, 16):
    ```
    ext/openssl/tests/ecc_custom_params.phpt
    ```
  - RHEL 8.10:
    ```
    ext/sockets/tests/socket_sendto_zerocopy.phpt
    ```

  _**Note:**_

  - For the OpenSSL and Phar test modules, RHEL systems require the following crypto policy setting before executing the tests:
    ```
    sudo update-crypto-policies --set LEGACY
    ```
  - On SLES 16, ensure `/etc/services` exists before running standard network function tests
    ```
    [ -f /etc/services ] || sudo ln -s /usr/etc/services /etc/services
    ```

  - _For the execution of `ext/pdo_mysql`,`ext/mysqli` and `ext/pdo_pgsql` test case modules, Mysql and Postgresql server needs to be up and running. Also should have a test database and needed environment variables set._
  - _To run individual test, you can execute the following command to execute the test by testname:_
    ```
    make test TESTS=xxx
    ```
    For example, if test stream_isatty_err.phpt fails, you can execute the individual test by:
    ```
    make test TESTS=tests/output/stream_isatty_err.phpt
    ```


## References:

- [PHP Website](https://www.php.net/)
- [PHP Wiki](https://wiki.php.net)
- [PHP Source Code](https://github.com/php/php-src)
- [PHP Installation Guide](https://www.php.net/manual/en/install.unix.debian.php)
