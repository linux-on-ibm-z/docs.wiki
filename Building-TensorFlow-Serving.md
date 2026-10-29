# Building TensorFlow Serving

The instructions provided here specify the steps to build [TensorFlow Serving](https://www.tensorflow.org/tfx/guide/serving) version 2.20.0 on Linux on IBM Z for the following distributions:

* Ubuntu (22.04, 24.04)

### _**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## 1. Build using script

TensorFlow Serving can be built manually using STEP 2.

Use the following commands to build TensorFlow Serving using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/TensorflowServing/). Please ensure `wget` is installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/TensorflowServing/2.20.0/build_tensorflow_serving.sh
bash build_tensorflow_serving.sh    [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 4. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## 2. Install Dependencies
### 2.1.  Install Basic Dependencies

```shell
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/TensorflowServing/2.20.0/patch"

sudo apt-get update
sudo apt-get install -y wget automake libtool
```

### 2.2. Install TensorFlow (Pre-requisite)

TensorFlow is a pre-requisite and is not built by this script. To install a TensorFlow refer - [Building-TensorFlow.md](https://github.ibm.com/loz/opensource-porting-s390x/blob/master/Tensorflow/build-instructions/Building-TensorFlow.md).

### 2.3.  Install Clang

```shell
cd $SOURCE_ROOT
sudo apt-get install -y lsb-release software-properties-common gnupg
wget https://apt.llvm.org/llvm.sh
chmod +x llvm.sh
sudo ./llvm.sh 21

sudo update-alternatives --install /usr/bin/clang clang /usr/bin/clang-21 110
sudo update-alternatives --install /usr/bin/clang++ clang++ /usr/bin/clang++-21 110
clang --version
```

### 2.4.  Install Bazel

```shell
cd $SOURCE_ROOT
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/7.4.1/build_bazel.sh
bash build_bazel.sh -y
sudo cp $SOURCE_ROOT/bazel/output/bazel /usr/local/bin/bazel
bazel --version
```

### 2.5.  Clone Boost

```shell
cd /tmp
git clone https://github.com/boostorg/boost
cd boost
git checkout b7b1371294b4bdfc8d85e49236ebced114bc1d8f
git submodule update --init --recursive
```

## 3. Build and Install

### 3.1. Download source code
```shell
cd $SOURCE_ROOT
git clone -b 2.20.0 https://github.com/tensorflow/serving
cd serving
```

### 3.2. Apply patches
```shell
curl -o tfs.patch $PATCH_URL/tfs.patch
git apply tfs.patch
  ```

### 3.3. Build TensorFlow Serving

Tensorflow Serving can be built as follows:

```shell
cd $SOURCE_ROOT/serving
bazel build --config=nativeopt --config=clang_local tensorflow_serving/...
```
_**Note:** TensorFlow Serving build is resource intensive operation. If build continues to fail try increasing the swap space or reducing the number of concurrent jobs by specifying `--jobs=n` in the build command above, where `n` is the number of concurrent jobs._

### 3.4. Install TensorFlow Serving Python API PIP package

_Requires TensorFlow already installed — see Section 2.2._
```bash
export GRPC_PYTHON_BUILD_SYSTEM_OPENSSL=True
pip3 install tensorflow-serving-api==2.20.0
```

Copy binary to access it from anywhere, make sure `/usr/local/bin` is in `$PATH`. Run command:

```bash
sudo cp bazel-bin/tensorflow_serving/model_servers/tensorflow_model_server /usr/local/bin/
tensorflow_model_server --version
```

The following output should be seen in the console:
```bash
TensorFlow ModelServer: 2.20.0+dev.sha.bc7e9d2b
TensorFlow Library: 2.20.0-dev0+selfbuilt
```

## 4. Execute Test Suite (Optional)

Run complete testsuite

```shell
cd $SOURCE_ROOT/serving
bazel test --config=nativeopt --config=clang_local tensorflow_serving/...
```

All test cases should pass.

_**Note:**_

* _Below test cases will fail if IPv6 is not enabled._
  ```
  //tensorflow_serving/util/net_http/server/internal:evhttp_request_test
  //tensorflow_serving/util/net_http/server/internal:evhttp_server_test
  ```

## 5. Verify TensorFlow Serving (Optional)

- Run TensorFlow Serving from command Line

```bash
cd $SOURCE_ROOT
export TESTDATA=$SOURCE_ROOT/serving/tensorflow_serving/servables/tensorflow/testdata
tensorflow_model_server --rest_api_port=8501 --model_name=half_plus_two \
  --model_base_path=$TESTDATA/saved_model_half_plus_two_cpu &

curl -d '{"instances": [1.0, 2.0, 5.0]}' \
  -X POST http://localhost:8501/v1/models/half_plus_two:predict
```

- Expected Output
```
{
    "predictions": [2.5, 3.0, 4.5
    ]
}
```

## References:
- https://www.tensorflow.org/tfx/guide/serving
- https://github.com/tensorflow/serving