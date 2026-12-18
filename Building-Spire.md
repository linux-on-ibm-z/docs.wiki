# Building SPIRE
The instructions provided below specify the steps to build [SPIRE](https://spiffe.io/) version 1.16.1 on Linux on IBM Z for the following distributions:
*   RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
*   SLES (15 SP7, 16)
*   Ubuntu (22.04, 24.04)

_**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build using script

If you want to build SPIRE using manual steps, go to Step 2.

Use the following commands to build SPIRE using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Spire). Please make sure you have `wget` installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Spire/1.16.1/build_spire.sh
# Build SPIRE
bash build_spire.sh   [Provide -t option for executing build with tests -y install-without-confirmation]
```

In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## 2. Install Dependencies
```bash
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Spire/1.16.1/patch"
```

*   RHEL 8.10
    ```bash
    sudo yum install -y curl wget git make gcc openssl-devel 
    ```

*   RHEL (9.6, 9.8, 10.0, 10.2)
    ```bash
    sudo yum install -y curl wget git make gcc openssl-devel
    ```
    
*   SLES (15 SP7, 16)
    ```bash
    sudo zypper install -y curl wget git-core make gcc openssl-devel which tar gzip awk
    ```

*   Ubuntu (22.04, 24.04)
    ```bash
    sudo apt-get update
    sudo apt-get install -y curl wget git make gcc libssl-dev libc6-dev
    ```
    
## 3. Build and Install SPIRE
```bash
cd $SOURCE_ROOT
git clone -b v1.16.1 https://github.com/spiffe/spire.git
cd spire/
curl -sSL $PATCH_URL/spire.patch | git apply - 
make
```

_**Notes:**_
* _Above command generates `spire-server`, `spire-agent` and `oidc-discovery-provider` binaries under `$SOURCE_ROOT/spire/bin` folder._
* _Follow instructions provided [here](https://spiffe.io/docs/latest/try/getting-started-linux-macos-x/#starting-the-spire-server) to get SPIRE running._


## 4. Run Unit Tests (Optional)
```bash
cd $SOURCE_ROOT/spire
make test
```

## References:
- https://spiffe.io/docs/latest/try/getting-started-linux-macos-x
- https://spiffe.io/docs/latest/spire-about/
