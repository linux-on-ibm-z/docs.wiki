# Building Sysdig

Below versions of Sysdig are available in respective distributions at the time of creation of these build instructions:
* Ubuntu 22.04 has `0.27.1`
* Ubuntu 24.04 has `0.36.0`

The instructions provided below specify the steps to build [Sysdig](https://sysdig.com/) version 0.41.4 on Linux on IBM Z for following distributions:
*    RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
*    SLES 15 SP7, 16
*    Ubuntu (22.04, 24.04)

_**Note:** the modern BPF probe requires `clang` 12 or later. SUSE does not provide a `clang` package for SLES 16 on s390x - the base product ships the LLVM 19 runtime libraries only, and SUSE Package Hub 16.0 builds `clang`/`llvm` for x86-64 only. Sysdig is therefore built on SLES 16 with the scap kernel module and no modern BPF probe._

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build using script

If you want to build Sysdig using manual steps, go to step 2.

Use the following commands to build Sysdig using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Sysdig). Please make sure you have wget installed.

```
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Sysdig/0.41.4/build_sysdig.sh

# Run bash build_sysdig.sh 
bash build_sysdig.sh  [Provide -t option for executing build with tests] 
```	
In case of error, check logs for more details or go to Step 2 to follow manual build steps.

## 2. Install dependencies
```sh
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Sysdig/0.41.4/patch/"
```

### 2.1.  Install Basic Dependencies

  * RHEL (8.10, 9.6, 9.8, 10.0, 10.2) - enable the CodeReady Builder repository, which provides `libstdc++-static`
    ```sh
    RHEL_MAJOR=$(. /etc/os-release; echo ${VERSION_ID%%.*})
    sudo subscription-manager repos --enable "codeready-builder-for-rhel-${RHEL_MAJOR}-s390x-rpms" || \
        sudo yum config-manager --set-enabled "codeready-builder-for-rhel-${RHEL_MAJOR}-s390x-rpms"
    ```

  * RHEL 8.10
    ```sh
    sudo yum install -y wget tar patch gcc gcc-c++ git bpftool clang pkg-config elfutils-libelf-devel kernel-devel kmod llvm perl libstdc++-static
    ```

  * RHEL (9.6, 9.8)
    ```sh
    sudo yum install -y wget tar patch gcc gcc-c++ git clang-19.1.7 llvm-19.1.7 pkg-config elfutils-libelf-devel kernel-devel kmod perl libstdc++-static
    ```
    
  * RHEL (10.0, 10.2)
    ```sh
    sudo yum install -y wget tar patch gcc gcc-c++ git bpftool clang cmake pkg-config elfutils-libelf-devel kernel-devel kmod llvm perl libstdc++-static
    ```

  * SLES 15 SP7

    SUSE Package Hub and the Development Tools module must be enabled, as they provide `clang19` and `llvm19`. If they are not already active:
    ```sh
    sudo SUSEConnect -p PackageHub/15.7/s390x
    sudo SUSEConnect -p sle-module-development-tools/15.7/s390x
    ```

    ```sh
    sudo zypper install -y curl wget tar patch git gcc gcc-c++ gcc14 gcc14-c++ zlib-devel libelf-devel pkg-config kmod openssl-devel cmake clang19 llvm19 bpftool
    ```
    _**Note:** `clang19`/`llvm19` are used in place of the unversioned `clang`/`llvm` packages, which on SLES 15 SP7 resolve to 7.0.1 - too old to compile the modern BPF probe, which requires 12 or later. The two cannot be installed side by side, as `clang19` and `clang7` both provide `/usr/bin/clang-cpp`. `clang19` is available only from SUSE Package Hub._

  * SLES 16
    ```sh
    sudo zypper install -y curl wget tar patch git make perl gcc gcc-c++ zlib-devel libelf-devel ncurses-devel pkgconf-pkg-config kmod libopenssl-devel cmake bpftool
    ```
    _**Note:** SLES 16 provides gcc 15 and cmake 3.31 as defaults, so no alternatives are needed. `ncurses-devel` is required because the bundled ncurses cannot be used here, see step 3.2. The package names differ from SLES 15: `libopenssl-devel` and `pkgconf-pkg-config`._

  * Configure GCC alternatives (SLES 15 SP7)
    ```sh
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 70
    sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-7 70
    sudo update-alternatives --set gcc /usr/bin/gcc-7
    sudo update-alternatives --set g++ /usr/bin/g++-7
    ```
    _**Note:** the default `gcc` must remain gcc 7, which is the compiler the SLES 15 SP7 kernel was built with. The scap kernel module is built by Kbuild using the default `gcc`, and a newer compiler produces a module that `modpost` rejects. gcc 14 is used for the rest of the build via the CMake options in step 3.2._

  * Ubuntu (22.04, 24.04)

    The `universe` component provides `clang` and `llvm` and must be enabled. From 24.04 the sources are in deb822 format, earlier releases use `/etc/apt/sources.list`:
    ```sh
    if [ -f /etc/apt/sources.list.d/ubuntu.sources ]; then
        sudo sed -i -E 's/^(Components:.*)$/\1 universe/' /etc/apt/sources.list.d/ubuntu.sources
    else
        sudo sed -i -E 's/^(deb .* main)$/\1 universe/' /etc/apt/sources.list
    fi
    ```

    ```sh
    sudo apt-get update
    sudo apt-get install curl wget tar patch git g++ gcc g++-11 zlib1g clang llvm linux-headers-generic cmake libelf-dev pkg-config kmod libssl-dev
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-11 11
    sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-11 11
    ```
    
### 2.2.  Install kernel headers matching the running kernel

_The scap kernel module must be built against headers that match the booted kernel. Installing the headers package without a version pulls the newest one in the repository, which is often **not** the running kernel, and the driver then fails to build._

  * RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
    ```sh
    sudo yum install -y "kernel-devel-$(uname -r)"
    ```

  * SLES (15 SP7, 16)
    ```sh
    KVER="$(uname -r | sed 's/-default$//')"
    DEVEL_VER=$(sudo zypper -n --no-refresh se -s --match-exact kernel-default-devel | awk -F'|' '{gsub(/ /,"",$4); print $4}' | grep "^${KVER}\." | head -1)
    sudo zypper install -y --oldpackage kernel-default-devel="${DEVEL_VER}"
    ```

  * Ubuntu (22.04, 24.04)
    ```sh
    sudo apt-get install -y "linux-headers-$(uname -r)"
    ```

### 2.3.  Install bpftool (For Ubuntu and RHEL 9.x)
```sh
cd $SOURCE_ROOT
git clone --recurse-submodules https://github.com/libbpf/bpftool.git
cd bpftool && cd src
make
sudo make install
```

### 2.4.  Install CMake from source (For RHEL 8.10, RHEL 9.x and Ubuntu 22.04 only)
```sh
cd $SOURCE_ROOT
wget -q https://cmake.org/files/v3.28/cmake-3.28.3.tar.gz
tar -xf cmake-3.28.3.tar.gz
cd cmake-3.28.3
./bootstrap
make -j"$(nproc)"
sudo make install
hash -r
cmake --version
```

### 2.5.  Build container plugin
```sh
GO_VERSION="1.25.0"
PLUGINS_VERSION="0.6.0"

# Install GO
cd $SOURCE_ROOT
wget -q https://go.dev/dl/go"${GO_VERSION}".linux-s390x.tar.gz
chmod ugo+r go"$GO_VERSION".linux-s390x.tar.gz
sudo tar -C /usr/local -xzf go"$GO_VERSION".linux-s390x.tar.gz
sudo ln -sf /usr/local/go/bin/go /usr/bin/
sudo ln -sf /usr/local/go/bin/gofmt /usr/bin/
export GOPATH=$SOURCE_ROOT
export PATH=$GOPATH/bin:$PATH
export CC=$(which gcc)
export CXX=$(which g++)
go version

cd $SOURCE_ROOT
git clone --depth 1 -b plugins/container/v${PLUGINS_VERSION} https://github.com/falcosecurity/plugins.git
cd plugins/plugins/container

# For SLES 15 SP7 only
make CC=/usr/bin/gcc-14 CXX=/usr/bin/g++-14 libcontainer.so

# For all other distros
make libcontainer.so

tar zcf $SOURCE_ROOT/container-${PLUGINS_VERSION}-linux-s390x.tar.gz libcontainer.so
```

## 3. Build and Install
### 3.1.  Download source code and patch
```sh
cd $SOURCE_ROOT
git clone -b 0.41.4 https://github.com/draios/sysdig.git
cd sysdig

wget -O $SOURCE_ROOT/container_plugin_cmake.patch $PATCH_URL/container_plugin_cmake.patch
sed -i "s#SOURCE_ROOT_PATH#$SOURCE_ROOT#g" $SOURCE_ROOT/container_plugin_cmake.patch
git apply $SOURCE_ROOT/container_plugin_cmake.patch

mkdir build
```

### 3.2. Configure

  * RHEL 8.10
    ```sh
    cd $SOURCE_ROOT/sysdig/build
    cmake -DCREATE_TEST_TARGETS=ON -DUSE_BUNDLED_DEPS=ON -DBUILD_SYSDIG_MODERN_BPF=OFF -DSYSDIG_VERSION=0.41.4 ..
    ```

  * RHEL (9.6, 9.8, 10.0, 10.2)
    ```sh
    cd $SOURCE_ROOT/sysdig/build
    cmake -DCREATE_TEST_TARGETS=ON -DUSE_BUNDLED_DEPS=ON -DSYSDIG_VERSION=0.41.4 ..
    ```

  * SLES 15 SP7
    ```sh
    cd $SOURCE_ROOT/sysdig/build
    cmake -DCMAKE_C_COMPILER=/usr/bin/gcc-14 -DCMAKE_CXX_COMPILER=/usr/bin/g++-14 -DMODERN_CLANG_EXE=/usr/bin/clang-19 -DCREATE_TEST_TARGETS=ON -DUSE_BUNDLED_DEPS=ON -DSYSDIG_VERSION=0.41.4 ..
    ```

  * SLES 16
    ```sh
    cd $SOURCE_ROOT/sysdig/build
    cmake -DCREATE_TEST_TARGETS=ON -DUSE_BUNDLED_DEPS=ON -DUSE_BUNDLED_NCURSES=OFF -DBUILD_SYSDIG_MODERN_BPF=OFF -DCMAKE_CXX_FLAGS="-include cstdint" -DSYSDIG_VERSION=0.41.4 ..
    ```
    _**Note:** the SLES 16 specific options are:_
    * _`USE_BUNDLED_NCURSES=OFF` - the bundled ncurses is configured `--without-cxx`, and on SLES 16 its configure sets `NCURSES_ENABLE_STDBOOL_H=0`. That makes `curses.h` define `bool` as an `int`, which breaks the C++ virtual overrides in `csysdig`. The distro `ncurses-devel` header handles C++ correctly._
    * _`CMAKE_CXX_FLAGS="-include cstdint"` - the bundled yaml-cpp 0.8.0 uses `uint16_t`/`uint32_t` in `src/emitterutils.cpp` without including `<cstdint>`, which gcc 15 no longer pulls in transitively._
    * _`BUILD_SYSDIG_MODERN_BPF=OFF` - the modern BPF probe requires `clang` 12 or later, which SUSE does not provide for SLES 16 on s390x. Sysdig uses the scap kernel module instead._

  * Ubuntu (22.04, 24.04)
    ```sh
    cd $SOURCE_ROOT/sysdig/build

    cmake -DCREATE_TEST_TARGETS=ON -DUSE_BUNDLED_DEPS=ON -DSYSDIG_VERSION=0.41.4 ..
    ```

### 3.3. Build Sysdig
```sh
cd $SOURCE_ROOT/sysdig/build
make
sudo make install
```
## 4. Testing (Optional)

* To run the whole unit test suite
```sh
cd $SOURCE_ROOT/sysdig/build/
make run-unit-test-libsinsp
```
All the test cases should pass.

## 5. Insert Sysdig driver module
```sh
#Unload any existing module
sudo rmmod scap || true

#Insert Sysdig kernel module
cd $SOURCE_ROOT/sysdig/build/driver/
sudo insmod scap.ko
```

## 6. Validate installation (optional)

* Validate Sysdig's version
    ```sh
    sysdig --version
    ```
  The output should be:
     ```sh
    sysdig version 0.41.4
    ```

* Validate sysdig and csysdig binaries
  ```sh
  sudo /usr/local/bin/sysdig
  sudo /usr/local/bin/csysdig
  ```

_**Note:**_
* _Refer to [this](https://github.com/draios/sysdig/wiki/How-to-Install-Sysdig-for-Linux#user-content-use-sysdig-as-non-root) for more information on running Sysdig as a non-root user._

## References:
- http://www.sysdig.com/
- https://github.com/draios/sysdig
- https://github.com/draios/sysdig/wiki/How-to-Install-Sysdig-from-the-Source-Code
