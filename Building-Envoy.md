# Building Envoy

The instructions provided below specify the steps to build [Envoy](https://www.envoyproxy.io/) version 1.40.2 on Linux on IBM Z for the following distributions:
*   RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
*   SLES (15 SP7, 16)
*   Ubuntu (22.04, 24.04)

_**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Build and Install Envoy

### 1. Build using script

If you want to build Envoy using manual steps, go to Step 2.

Use the following commands to build Envoy using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Envoy). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Envoy/1.40.2/build_envoy.sh

# Build Envoy
bash build_envoy.sh   [Provide -t option for executing build with tests]
```

In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### 2. Install Dependencies

```bash
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Envoy/1.40.2/patch/"
```

#### 2.1. Install Basic Dependencies

*   RHEL (8.10, 9.6, 9.8)
    ```bash
    sudo yum install -y wget git zip unzip patch gcc-toolset-12-gcc gcc-toolset-12-gcc-c++ gcc-toolset-12-libstdc++-devel gcc-toolset-12-binutils-devel gcc-toolset-12-annobin-plugin-gcc gcc-toolset-12-libatomic-devel pkgconf-pkg-config openssl-devel java-21-openjdk-devel python3.11 file

    # set gcc 12 as default
    source /opt/rh/gcc-toolset-12/enable

    # set JAVA_HOME location
    export JAVA_HOME=/usr/lib/jvm/java-21-openjdk
    export PATH=$JAVA_HOME/bin:$PATH
    ```

*   RHEL (10.0, 10.2)
    ```bash
    sudo yum install -y wget git zip unzip patch gcc gcc-c++ libatomic libstdc++-devel pkgconf-pkg-config openssl-devel java-21-openjdk-devel python3 file diffutils

    # set JAVA_HOME location
    export JAVA_HOME=/usr/lib/jvm/java-21-openjdk
    export PATH=$JAVA_HOME/bin:$PATH
    ```

*   SLES 15 SP7
    ```bash
    sudo zypper install -y awk autoconf libtool patch pkg-config wget git gcc-c++ gzip make cmake python311 java-21-openjdk-devel unzip zip tar xz libopenssl-devel zlib-devel which

    # set JAVA_HOME location
    export JAVA_HOME=/usr/lib64/jvm/java-21-openjdk
    export PATH=$JAVA_HOME/bin:$PATH
    ```

*   SLES 16
    ```bash
    sudo zypper install -y awk autoconf libtool patch pkg-config wget git gcc13-c++ gzip make cmake python3 java-21-openjdk-devel unzip zip tar xz libopenssl-devel zlib-devel which

    sudo update-alternatives --install /usr/bin/cc cc /usr/bin/gcc-13 12
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 12
    sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-13 12
    sudo update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++-13 12

    # set JAVA_HOME location
    export JAVA_HOME=/usr/lib64/jvm/java-21-openjdk
    export PATH=$JAVA_HOME/bin:$PATH
    ```

*   Ubuntu 22.04
    ```bash  
    sudo apt-get update
    sudo apt-get install -y autoconf wget git libtool patch python3-pip unzip virtualenv pkg-config locales libssl-dev build-essential openjdk-21-jdk-headless python3 python3-dev zip

    # Install GCC 12 from repo
    sudo apt-get install -y gcc-12 g++-12

    sudo update-alternatives --install /usr/bin/cc cc /usr/bin/gcc-12 12
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-12 12
    sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-12 12
    sudo update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++-12 12

    export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-s390x
    export PATH=$JAVA_HOME/bin:$PATH
    ```

*   Ubuntu 24.04
    ```bash
    sudo apt-get update
    sudo apt-get install -y autoconf wget git libtool patch python3-pip virtualenv pkg-config locales gcc g++ openssl libssl-dev build-essential openjdk-21-jdk-headless python3 zip unzip

    export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-s390x
    export PATH=$JAVA_HOME/bin:$PATH
    ```

#### 2.2. Install Go 1.27.3
```bash
GO_VERSION="1.27.3"
GO_SHA="62e109a6280a073c9025e1b51ea298ec1d3575d3ce62238721311f5ff2c854e6"
cd "$SOURCE_ROOT"
wget -q "https://go.dev/dl/go${GO_VERSION}.linux-s390x.tar.gz"
echo "${GO_SHA}  go${GO_VERSION}.linux-s390x.tar.gz" | sha256sum -c -
sudo mkdir -p "/usr/local/go-${GO_VERSION}"
sudo tar -C "/usr/local/go-${GO_VERSION}" --strip-components=1 -xzf "go${GO_VERSION}.linux-s390x.tar.gz"
rm -f "go${GO_VERSION}.linux-s390x.tar.gz"
export GOROOT="/usr/local/go-${GO_VERSION}"
export PATH="$GOROOT/bin:$PATH"
go version
```

#### 2.3. Install Bazel 8.8.1
```bash
cd $SOURCE_ROOT
mkdir bazel-src && cd bazel-src
wget https://github.com/bazelbuild/bazel/releases/download/8.8.1/bazel-8.8.1-dist.zip
unzip -q bazel-8.8.1-dist.zip
chmod -R +w .
export _JAVA_OPTIONS="-XX:TieredStopAtLevel=1"
env EXTRA_BAZEL_ARGS="--tool_java_runtime_version=local_jdk" BAZEL_DEV_VERSION_OVERRIDE="8.8.1" bash ./compile.sh
sudo cp output/bazel /usr/local/bin/
```

#### 2.4. Build and install cargo-bazel 0.74.0

```bash
cd "$SOURCE_ROOT"
wget -q -O "$SOURCE_ROOT/cargo-bazel" "https://github.com/bazelbuild/rules_rust/releases/download/0.74.0/cargo-bazel-s390x-unknown-linux-gnu"
chmod +x "$SOURCE_ROOT/cargo-bazel"

export d="$HOME/.cargo/registry/index"
mkdir -p "$d/index.crates.io-1949cf8c6b5b557f"
printf '{\n  "dl": "https://static.crates.io/crates",\n  "api": "https://crates.io"\n}\n' > "$d/index.crates.io-1949cf8c6b5b557f/config.json"
ln -sfn index.crates.io-1949cf8c6b5b557f "$d/index.crates.io-7f555b6b8ccf4919"
```

#### 2.5. Build and Install Clang

##### 2.5.1 Install Dependencies

*   RHEL (8.10, 9.6, 9.8, 10.0, 10.2)

```bash
sudo dnf install -y "https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm" # Only for RHEL 8.*
sudo dnf install -y "https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm" # Only for RHEL 9.*
sudo dnf install -y "https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm" # Only for RHEL 10.*
sudo yum install -y gcc-c++ git cmake ninja-build chrpath elfutils-libelf-devel libffi-devel patchutils xz xz-libs python3 libedit-devel ncurses-devel binutils-devel libxml2-devel jsoncpp-devel pkg-config procps zlib-devel libzstd-devel libpfm-devel
```

*   SLES 15 SP7

```bash
gpp_pkg="gcc-c++"
sudo zypper install -y ${gpp_pkg} git cmake ninja chrpath libelf-devel libffi-devel patchutils xz xz-devel python3 libedit-devel ncurses-devel binutils-devel libxml2-devel jsoncpp-devel pkg-config procps zlib-devel libzstd-devel libpfm-devel
```

*   SLES 16

```bash
gcc_version="13"
gpp_pkg="gcc${gcc_version}-c++"
sudo zypper install -y ${gpp_pkg} git cmake ninja chrpath libelf-devel libffi-devel patchutils xz xz-devel python3 libedit-devel ncurses-devel binutils-devel libxml2-devel jsoncpp-devel pkg-config procps zlib-devel libzstd-devel libpfm-devel
```

*   Ubuntu (22.04, 24.04)

```bash
sudo apt-get update
sudo apt-get install -y cmake ninja-build chrpath libelf-dev libffi-dev patchutils xz-utils python3 libedit-dev libncurses-dev binutils-dev libxml2-dev libjsoncpp-dev pkg-config procps zlib1g-dev libzstd-dev libpfm4-dev
```

##### 2.5.2 Configure Build

```bash
mkdir -p "$SOURCE_ROOT/clang-build"
cd "$SOURCE_ROOT/clang-build"
cat << 'EOF' > Release-s390x.cmake
set_instrument_and_final_stage_var(LLVM_TARGETS_TO_BUILD "Native" STRING)

set(COMPILER_RT_USE_BUILTINS_LIBRARY OFF CACHE BOOL "")
set_instrument_and_final_stage_var(COMPILER_RT_USE_BUILTINS_LIBRARY "OFF" BOOL)
set(COMPILER_RT_BUILD_BUILTINS OFF CACHE BOOL "")
set_instrument_and_final_stage_var(COMPILER_RT_BUILD_BUILTINS "OFF" BOOL)
set(LIBCXX_USE_COMPILER_RT OFF CACHE BOOL "")
set_instrument_and_final_stage_var(LIBCXX_USE_COMPILER_RT "OFF" BOOL)
set(LIBCXXABI_USE_COMPILER_RT OFF CACHE BOOL "")
set_instrument_and_final_stage_var(LIBCXXABI_USE_COMPILER_RT "OFF" BOOL)
set(LIBCXXABI_USE_LLVM_UNWINDER OFF CACHE BOOL "")
set_instrument_and_final_stage_var(LIBCXXABI_USE_LLVM_UNWINDER "OFF" BOOL)
set(LLVM_BUILD_DOCS OFF CACHE BOOL "")
set_instrument_and_final_stage_var(LLVM_BUILD_DOCS "OFF" BOOL)
set(LLVM_TEMPORARILY_ALLOW_OLD_TOOLCHAIN ON CACHE BOOL "")
set_instrument_and_final_stage_var(LLVM_TEMPORARILY_ALLOW_OLD_TOOLCHAIN "ON" BOOL)
set(LLVM_ENABLE_CURL OFF CACHE BOOL "")
set_instrument_and_final_stage_var(LLVM_ENABLE_CURL "OFF" BOOL)

set_instrument_and_final_stage_var(PACKAGE_VENDOR "LoZ Open Source Ecosystem (https://www.ibm.com/community/z/open-source)" STRING)

if(LLVM_RELEASE_CLANG_SYSTEMZ_DEFAULT_ARCH)
  set(CLANG_SYSTEMZ_DEFAULT_ARCH "${LLVM_RELEASE_CLANG_SYSTEMZ_DEFAULT_ARCH}" CACHE STRING "")
  set_instrument_and_final_stage_var(CLANG_SYSTEMZ_DEFAULT_ARCH "${LLVM_RELEASE_CLANG_SYSTEMZ_DEFAULT_ARCH}" STRING)
endif()
EOF

git clone -b "llvmorg-22.1.8" --depth=1 https://github.com/llvm/llvm-project.git
```

##### 2.5.3 Build Clang

 The Stage 2 Clang build must use GCC 13 on SLES 16. The commands below select the appropriate host compiler and pass its GCC installation directory to the bootstrap build. For all other supported distributions, the system GCC/G++ toolchain is used.

```bash
cd "$SOURCE_ROOT/clang-build"
mkdir build

# Identify the distribution and select the System Z default architecture.
source /etc/os-release
DISTRO="$ID-$VERSION_ID"
z_default_arch="z13"

case "$DISTRO" in
  rhel-9.* | rhel-10.* | sles-16.*)
    z_default_arch="z14"
    ;;
  sles-15.*)
    z_default_arch="zEC12"
    ;;
esac

host_cc="gcc"
host_cxx="g++"
gcc_install_dir=""
cmake_extra_args=()

# Use GCC 13 for the Stage 2 build on SLES 16.
case "$DISTRO" in
  sles-16.*)
    host_cc="gcc-13"
    host_cxx="g++-13"
    gcc_install_dir="/usr/lib64/gcc/s390x-suse-linux/13"
    ;;
esac


env CC="$host_cc" CXX="$host_cxx" \
  cmake -G "Ninja" -B build -S llvm-project/llvm \
    -DLLVM_RELEASE_ENABLE_LTO="OFF" -DLLVM_RELEASE_ENABLE_PGO=OFF \
    -DBOOTSTRAP_CLANG_BOLT=OFF -DBOOTSTRAP_BOOTSTRAP_CLANG_BOLT=OFF \
    -DLLVM_PARALLEL_LINK_JOBS=4 \
    -DBOOTSTRAP_LLVM_PARALLEL_LINK_JOBS=4 \
    -DLLVM_RELEASE_ENABLE_RUNTIMES="compiler-rt;libcxx;libcxxabi" \
    -DLLVM_RELEASE_ENABLE_PROJECTS="clang;lld;clang-tools-extra" \
    -DLLVM_RELEASE_CLANG_SYSTEMZ_DEFAULT_ARCH="$z_default_arch" \
    "${cmake_extra_args[@]}" \
    -C llvm-project/clang/cmake/caches/Release.cmake \
    -C Release-s390x.cmake

ninja -C build stage2-package

cd "$SOURCE_ROOT"
tar xf "${SOURCE_ROOT}/clang-build/build/tools/clang/stage2-bins/LLVM-22.1.8-Linux.tar.xz"
rm -rf "${SOURCE_ROOT}/clang-build"
```

### 3. Build and Install Envoy

*   Download Envoy and Apply Patches
    ```bash
    cd "$SOURCE_ROOT"/
    git clone --depth 1 -b v1.40.2 https://github.com/envoyproxy/envoy.git
    cd envoy

    # Download patches
    wget -q "$PATCH_URL/envoy-src.patch"
    wget -q "$PATCH_URL/prepare_envoy.py"
    wget -q "$PATCH_URL/boringssl-s390x.patch"
    wget -q "$PATCH_URL/grpc-s390x.patch"
    wget -q "$PATCH_URL/highway-s390x.patch"
    wget -q "$PATCH_URL/proxy_wasm_cpp_host-s390x.patch"
    wget -q "$PATCH_URL/quiche-s390x.patch"
    wget -q "$PATCH_URL/toolchains_llvm-s390x.patch"
    wget -q "$PATCH_URL/v8-s390x.patch"
    wget -q "$PATCH_URL/luajit-s390x.patch"

    # Apply Envoy patches and prepare Bzlmod configuration
    git apply envoy-src.patch

    mkdir -p bazel/s390x-patches
    cp boringssl-s390x.patch grpc-s390x.patch highway-s390x.patch proxy_wasm_cpp_host-s390x.patch quiche-s390x.patch toolchains_llvm-s390x.patch v8-s390x.patch luajit-s390x.patch
    bazel/s390x-patches/

    SOURCE_ROOT="$SOURCE_ROOT" python3 prepare_envoy.py
    ```

*   Build Envoy
    ```bash
    bazel build envoy -c opt --repo_env=CARGO_BAZEL_REPIN=true --repo_env=CARGO_BAZEL_ISOLATED=false
    ```

The binary will be generated in `$SOURCE_ROOT/envoy/bazel-bin/source/exe/envoy-static`.

*   Verify the version of Envoy
    ```bash
    $SOURCE_ROOT/envoy/bazel-bin/source/exe/envoy-static --version
    ```
    Output should be similar to:
    ```bash
    $SOURCE_ROOT/envoy/bazel-bin/source/exe/envoy-static  version: b2d89e0ae53916f28770771fbdd49c5c99c5c5a2/1.40.2/Modified/RELEASE/BoringSSL
    ```

### 4. Test (optional)

    cd $SOURCE_ROOT/envoy

*   Run Tests
    ```bash
    bazel test //test/... -c opt --config=clang --keep_going --test_output=errors --repo_env=CARGO_BAZEL_REPIN=true --repo_env=CARGO_BAZEL_ISOLATED=false
    ```
*   Some tests are flaky and will pass after rerun. Individual tests can be re-run with a command like:

        ```bash
        bazel test <bazel test target> -c opt --repo_env=CARGO_BAZEL_REPIN=true --repo_env=CARGO_BAZEL_ISOLATED=false
        ```
_**Notes:**_

*   _Use ```--keep_going``` to allow Bazel to continue building and executing remaining Envoy targets/tests despite the non-critical base_pip3_aioquic and base_pip3_uvloop wheel build failures. These failures are confined to optional Python tooling and do not impact Envoy runtime or C++ test coverage._
*   Below test cases will fail if IPv6 is not enabled.
  
      ```
      //test/extensions/filters/http/rbac:rbac_filter_integration_test
      //test/extensions/clusters/redis:redis_cluster_integration_test
      //test/extensions/filters/network/redis_proxy:redis_proxy_integration_test
      //test/extensions/filters/network/sni_dynamic_forward_proxy:proxy_filter_integration_test
      //test/extentions/filters/udp/udp_proxy/session_filters/dynamic_forward_proxy:dynamic_forward_proxy_filter_integration_test
      ```

### References:
- https://github.com/envoyproxy/envoy/blob/v1.40.2/bazel/README.md
