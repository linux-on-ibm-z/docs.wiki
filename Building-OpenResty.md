# Building OpenResty

The instructions provided below specify the steps to build [OpenResty](https://openresty.org/en/) version 1.31.9.1 on Linux on IBM Z for the following distributions:

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
* SLES (15 SP7, 16)
* Ubuntu (22.04, 24.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Build and Install OpenResty

### 1. Build using script

If you want to build OpenResty using manual steps, go to Step 2.

Use the following commands to build OpenResty using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/OpenResty). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/OpenResty/1.31.9.1/build_openresty.sh
# Build OpenResty
bash build_openresty.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 10. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### 2. Install the dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```
  
* RHEL (8.10, 9.6, 9.8)

  ```bash
  sudo yum install -y openssl-devel curl tar wget make gcc dos2unix perl patch pcre-devel zlib-devel perl-App-cpanminus git iproute
  ```
  
* RHEL (10.0, 10.2)

  ```bash
  sudo yum install -y openssl-devel openssl procps-ng curl tar wget make gcc dos2unix perl patch pcre2-devel zlib-devel perl-App-cpanminus git iproute
  ```
  
* SLES (15 SP7, 16)

  ```bash
  sudo zypper install -y binutils coreutils curl diffutils dos2unix findutils gawk gcc git gzip iproute2 make openssl openssl-devel procps patch pcre-devel perl perl-App-cpanminus tar wget which zlib-devel
  ```
  
* Ubuntu (22.04, 24.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y --no-install-recommends axel build-essential ca-certificates cpanminus dos2unix git libgd-dev libpcre3 libpcre3-dev libpq-dev mercurial patch perl wget
  sudo ln -s /usr/bin/make /usr/bin/gmake  # Only if /usr/bin/gmake doesn't exist
  ```
  
### 3. Clone OpenResty repository
```bash
cd $SOURCE_ROOT
git clone -b v1.31.9.1 https://github.com/openresty/openresty.git
```
### 4. Install PCRE2-JIT
```bash
cd $SOURCE_ROOT/openresty
mkdir -p download-cache
export JOBS=3
export PCRE_VER=10.47
export PCRE_PREFIX=/opt/pcre2
export PCRE_LIB="$PCRE_PREFIX/lib"
export PCRE_INC="$PCRE_PREFIX/include"
export OPENSSL_VER=3.5.7
export OPENSSL_PATCH_VER=3.5.5
export OPENSSL_PREFIX=/opt/ssl3
export OPENSSL_LIB=/opt/ssl3/lib
export OPENSSL_INC=/opt/ssl3/include
export OPENRESTY_PREFIX=/opt/openresty
wget -P download-cache \
"https://github.com/PCRE2Project/pcre2/releases/download/pcre2-${PCRE_VER}/pcre2-${PCRE_VER}.tar.gz"
tar -xzf "download-cache/pcre2-${PCRE_VER}.tar.gz"
cd "pcre2-${PCRE_VER}"
./configure --prefix="$PCRE_PREFIX" --enable-jit --enable-utf --enable-unicode-properties
make -j$JOBS
sudo env PATH="$PATH" make install
```
### 5. Download the source code
```bash
cd $SOURCE_ROOT/openresty
wget https://openresty.org/download/openresty-1.31.9.1.tar.gz
tar xvf openresty-1.31.9.1.tar.gz
```

### 6. Build OpenSSL
```bash
cd "$SOURCE_ROOT/openresty"
wget -P download-cache \
"https://github.com/openssl/openssl/releases/download/openssl-${OPENSSL_VER}/openssl-${OPENSSL_VER}.tar.gz"
tar -zxf "download-cache/openssl-${OPENSSL_VER}.tar.gz"
cd "openssl-${OPENSSL_VER}"
patch -p1 < "$SOURCE_ROOT/openresty/patches/openssl-${OPENSSL_PATCH_VER}-sess_set_get_cb_yield.patch"
./config no-threads shared enable-ssl3 enable-ssl3-method -g --libdir=lib --prefix="$OPENSSL_PREFIX" -DPURIFY
make "-j$JOBS"
sudo make PATH="$PATH" install_sw
```

### 7. Clone test-nginx
```bash
cd "$SOURCE_ROOT/openresty"
rm -rf test-nginx
git clone --depth 1 https://github.com/openresty/test-nginx.git
```
### 8. Build and Install OpenResty
```bash
cd "$SOURCE_ROOT/openresty"
util/mirror-tarballs
cd "$SOURCE_ROOT/openresty/openresty-$(./util/ver)"
export PATH="$PATH:/sbin"  # Only on SLES
            ./configure \
                --with-http_v3_module \
                --with-stream_realip_module \
                --with-http_realip_module \
                --prefix="$OPENRESTY_PREFIX" \
                --with-cc-opt="-I$PCRE_INC -I$OPENSSL_INC" \
                --with-ld-opt="-L$PCRE_LIB -L$OPENSSL_LIB -Wl,-rpath,$PCRE_LIB:$OPENSSL_LIB" \
                --with-pcre-jit \
                --with-http_ssl_module \
                --with-debug \
                "-j$JOBS"
make "-j$JOBS"
sudo make install
cd ..
export PATH="/opt/openresty/bin:/opt/openresty/nginx/sbin:$PATH"
```

### 9. Testing (Optional)
#### 9.1. Install cpan modules

```bash
sudo cpanm --notest Test2::Suite Test::Nginx IPC::Run3 IPC::Run
```

#### 9.2. Run test cases

```bash
cd $SOURCE_ROOT/openresty
nginx -V
ldd "$(command -v nginx)" | grep -E 'luajit|ssl|pcre'
prove -Itest-nginx/inc -Itest-nginx/lib -I. -r t/
```
All the test cases should pass.

### 10. Verify installed OpenResty version (Optional)

```bash
resty -V
resty -e 'print("hello, world")'
```

### References:

- https://openresty.org/
- https://openresty.org/en/getting-started.html
