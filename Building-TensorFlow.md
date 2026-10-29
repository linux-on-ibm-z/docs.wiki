# Building TensorFlow

The instructions provided below specify the steps to build [TensorFlow](https://www.tensorflow.org/) version 2.21.0 on Linux on IBM Z for the following distributions:

* Ubuntu (22.04, 24.04)

### _**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## 1. Build using script

If you want to build TensorFlow using manual steps, go to STEP 2.

Use the following commands to build TensorFlow using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Tensorflow). Please make sure you have `wget` installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Tensorflow/2.21.0/build_tensorflow.sh

# Build Tensorflow
bash build_tensorflow.sh [Provide -t option for executing build with tests, -p option (mandatory) for choosing the Python version from {3.10, 3.11, 3.12, 3.13}]
```

If the build completes successfully, go to STEP 4. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## 2. Install dependencies

```shell
export SOURCE_ROOT=/<source_root>/
```
* Only when choosing Python version 3.10
  ```shell
  PYTHON_V=3.10
  PY_VERSION=3.10.6
  ```
* Only when choosing Python version 3.11
  ```shell
  PYTHON_V=3.11
  ```
* Only when choosing Python version 3.12
  ```shell
  PYTHON_V=3.12
  ```
* Only when choosing Python version 3.13
  ```shell
  PYTHON_V=3.13
  ```

### 2.1.  Install Basic Dependencies

 ```shell
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install wget python3-dev python3-pip python3-venv libhdf5-dev gfortran libopenblas-dev -y
export GRPC_PYTHON_BUILD_SYSTEM_OPENSSL=True
  ```

### 2.2.  Install Clang

```shell
cd $SOURCE_ROOT
sudo apt-get install -y lsb-release software-properties-common gnupg
wget https://apt.llvm.org/llvm.sh
chmod +x llvm.sh
sudo ./llvm.sh 22
```

### 2.3.  Install Bazel

```shell
cd $SOURCE_ROOT
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/7.4.1/build_bazel.sh
bash build_bazel.sh -y
sudo cp $SOURCE_ROOT/bazel/output/bazel /usr/local/bin/bazel
bazel --version
```
    
### 2.4.  Install Python (Only for installing Python version 3.10 during build)

```shell
cd $SOURCE_ROOT
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Python3/$PY_VERSION/build_python3.sh
sed -i 's/apt-get install/DEBIAN_FRONTEND=noninteractive apt-get install/g' build_python3.sh
sed -i 's/ubuntu-20.04/ubuntu-24.04/g' build_python3.sh    # For Ubuntu 24.04 only
bash build_python3.sh -y
python3 --version
pip3 --version
```

### 2.5.  Install Numpy wheel (Only for installing Python version 3.10 during build)

```shell
cd $SOURCE_ROOT
python3 -m pip install -U --user pip
python3 -m pip wheel numpy==2.2.6 # For Python version 3.10

NUMPY_WHEEL_FILE=$(realpath "$(ls numpy-*.whl | head -n 1)")
NUMPY_WHEEL_HASH=$(sha256sum "$NUMPY_WHEEL_FILE" | awk '{print $1}')
```

### 2.6.  Build ICU data in big-endian format

```shell
cd $SOURCE_ROOT
export ICU_MAJOR_VERSION="69"
export ICU_RELEASE="release-${ICU_MAJOR_VERSION}-1"
git clone --depth 1 --single-branch --branch "$ICU_RELEASE" https://github.com/unicode-org/icu.git
cd icu/icu4c/source/
# create ./filters.json
cat << 'EOF' > filters.json
{
  "localeFilter": {
    "filterType": "language",
    "includelist": [
      "en"
    ]
  }
}
EOF
ICU_DATA_FILTER_FILE=filters.json ./runConfigureICU Linux
make clean && make
# Workaround makefile issue where not all of the resource files may have been processed
find data/out/build/ -name '*pool.res' -print0 | xargs -0 touch
make
cd data/out/tmp
LD_LIBRARY_PATH=../../../lib ../../../bin/genccode "icudt${ICU_MAJOR_VERSION}b.dat"
echo "U_CAPI const void * U_EXPORT2 uprv_getICUData_conversion() { return icudt${ICU_MAJOR_VERSION}b_dat.bytes; }" >> "icudt${ICU_MAJOR_VERSION}b_dat.c"
cp icudt${ICU_MAJOR_VERSION}b_dat.c icu_conversion_data_big_endian.c
gzip icu_conversion_data_big_endian.c
split -a 3 -b 100000 icu_conversion_data_big_endian.c.gz icu_conversion_data_big_endian.c.gz.
```

## 3. Build TensorFlow
### 3.1. Download source code
  ```shell
  cd $SOURCE_ROOT
  git clone -b v2.21.0 --depth 1 https://github.com/tensorflow/tensorflow
  cd tensorflow
  ```

### 3.2. Apply patches
  ```shell
  curl -o tf_v2.21.0.patch https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Tensorflow/2.21.0/patch/tf_v2.21.0.patch
  patch -p1 < tf_v2.21.0.patch
  rm -f tf_v2.21.0.patch
  # Only while using Python version 3.10
  sed -i \
    -e "s|NUMPY_WHEEL_FILE|$NUMPY_WHEEL_FILE|g" \
    -e "s|NUMPY_WHEEL_HASH|$NUMPY_WHEEL_HASH|g" \
    requirements_lock_3_*.txt
  ```

### 3.3. Copy the big-endian version of ICU data
  ```shell
  cp ${SOURCE_ROOT}/icu/icu4c/source/data/out/tmp/icu_conversion_data_big_endian.c.gz.* third_party/icu/data/
  ```

### 3.4. Configure
  ```shell
  yes "" | CLANG_COMPILER_PATH=/usr/bin/clang-22 ./configure
  ```

### 3.5. Build TensorFlow wheel
  ```shell
  bazel build //tensorflow/tools/pip_package:wheel --repo_env=WHEEL_NAME=tensorflow --repo_env=HERMETIC_PYTHON_VERSION=$PYTHON_V --config=release_linux_base
  ```

_**Notes:**_
* _TensorFlow build is resource intensive operation. If build continues to fail try increasing the swap space and reduce the number of concurrent jobs by specifying `--jobs=n` in the build command above, where `n` is the number of concurrent jobs._

* _Building TensorFlow from source can use a lot of RAM. If your system is memory-constrained, limit Bazel's RAM usage with: --local_ram_resources=2048._

## 4.  Install TensorFlow wheel

* The Python version provided during the build (using --repo_env=HERMETIC_PYTHON_VERSION or using -p option), the SAME Python version must be used to install the generated wheel. If the system Python version differs from the explicitly specified version, install the required Python version as described in Step 2.4 before proceeding.

### 4.1. Python environment
  ```shell
  python3 -m venv tf
  source tf/bin/activate
  pip3 install --upgrade pip
  ```

### 4.2. Installing Tensorflow wheel
  ```shell
  cd $SOURCE_ROOT/tensorflow
  GRPC_PYTHON_BUILD_SYSTEM_OPENSSL=True pip3 install bazel-bin/tensorflow/tools/pip_package/wheel_house/tensorflow-2.21.0*-cp*-cp*-linux_s390x.whl
  ```

## 5. Verify TensorFlow (Optional)
Run TensorFlow from command Line and check the installed version
```shell
$ cd $SOURCE_ROOT
$ python -c "import tensorflow as tf; print(tf.__version__)"
2.21.0

$ python
>>> import tensorflow as tf
>>> tf.add(1, 2).numpy()
3
>>> hello = tf.constant('Hello, TensorFlow!')
>>> hello.numpy()
b'Hello, TensorFlow!'
>>>
```

## 6. Execute Test Suite (Optional)

* Run complete testsuite
  ```shell
  cd $SOURCE_ROOT/tensorflow
  bazel test  --repo_env=WHEEL_NAME=tensorflow  --repo_env=HERMETIC_PYTHON_VERSION=$PYTHON_V  --config=release_linux_base --config=linux_cpu_wheel_test --config=linux_cpu_pycpp_test
  ```

* Run individual test
  ```shell
  bazel test --repo_env=WHEEL_NAME=tensorflow --repo_env=HERMETIC_PYTHON_VERSION=$PYTHON_V --config=release_linux_base //tensorflow/<module_name>:<testcase_name>
  ```

  For example,
  ```shell
  bazel test --repo_env=USE_PYWRAP_RULES=1 --repo_env=WHEEL_NAME=tensorflow --repo_env=HERMETIC_PYTHON_VERSION=$PYTHON_V //tensorflow/core/kernels:shape_ops_test
  ```

_**Note:**_
* If the build fails while fetching LLVM with an error like `Checksum was 00b1077e… but wanted 3f986184…`, disable the LLVM checksum check before building:
  ```bash
  sed -i 's/LLVM_SHA256 = ".*"/LLVM_SHA256 = ""/' third_party/xla/third_party/llvm/workspace.bzl
  ```

* _Below test cases fail during test execution on s390x; the fix is in progress._ 
  ```
  //tensorflow/compiler/mlir/lite/tests/flatbuffer2mlir:dense_constants.mlir.test
  //tensorflow/compiler/mlir/lite/tests/flatbuffer2mlir:dense_constants_offset.mlir.test
  ```

## 7. Model Training Verification (Optional)
Follow the instructions provided [here](https://www.tensorflow.org/tutorials/quickstart/beginner) to verify TensorFlow v2.21.0.

## References:
- https://www.tensorflow.org/ 
- https://github.com/tensorflow/tensorflow 
