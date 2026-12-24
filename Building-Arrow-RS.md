# Building Arrow RS

The instructions provided below specify the steps to build [Apache Arrow RS](https://github.com/apache/arrow-rs) version 60.2.0 on Linux on IBM Z for following distributions:

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
* SLES (15 SP7, 16)
* Ubuntu (22.04, 24.04)

### **_General Notes:_**

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory /<source_root>/ will be referred to in these instructions; by default this is the directory from which the build script is run._

## 1. Build using script

If you want to build Arrow RS using manual steps, go to Step 2.

Use the following commands to build Arrow RS using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/ApacheArrowRS). Please make sure you have `wget` installed.

```bash
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheArrowRS/60.2.0/build_arrow_rs.sh

# Build Arrow RS
bash build_arrow_rs.sh    [Provide -t option for executing build with tests]
```

In case of error, check `logs` for more details or go to Step 2 to follow manual build steps.

## 2. Install Dependencies

```bash
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheArrowRS/60.2.0/patch"
```

### 2.1. Install Basic Dependencies

* RHEL 8.10

  ```bash
  sudo yum install -y \
      gcc gcc-c++ make curl wget git pkgconfig \
      protobuf-compiler cmake patch \
      python3.12 python3.12-devel ca-certificates
  sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.12 11
  ```

* RHEL (9.6, 9.8, 10.0, 10.2)

  ```bash
  sudo yum install -y \
      gcc gcc-c++ make curl wget git pkgconfig \
      protobuf-compiler cmake patch ca-certificates
  ```

* SLES 15 SP7

  ```bash
  sudo zypper install -y \
      gcc gcc-c++ make curl wget git pkg-config \
      protobuf-devel cmake patch \
      python311 python311-devel ca-certificates
  sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.11 11
  ```

* SLES 16

  ```bash
  sudo zypper install -y \
      gcc gcc-c++ make curl wget git pkg-config \
      protobuf-devel cmake patch ca-certificates
  ```

* Ubuntu (22.04, 24.04)

  ```bash
  sudo apt-get update -q
  sudo DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
      build-essential curl wget git pkg-config \
      protobuf-compiler cmake patch ca-certificates \
      python3 python3-dev
  ```

### 2.2. Install Rust Toolchain

```bash
wget -qO- https://sh.rustup.rs | sh -s -- -y --default-toolchain stable
source "$HOME/.cargo/env"
```

The repository pins its toolchain in `rust-toolchain.toml` (`channel = "1.99.1"`). It is installed explicitly in Step 3 once the source is cloned.

## 3. Build and Install

```bash
# Clone the repository
cd $SOURCE_ROOT
git clone --depth 1 --branch 60.2.0 https://github.com/apache/arrow-rs
cd arrow-rs
git submodule update --init --recursive

# Install the toolchain pinned by the repository (1.99.1)
rustup toolchain install "$(sed -n 's/^channel *= *"\(.*\)"/\1/p' rust-toolchain.toml)" --profile minimal
rustup show

# Download and apply the s390x patch
wget -q "$PATCH_URL/arrow-rs.patch" -O /tmp/arrow-rs.patch
patch -p1 < /tmp/arrow-rs.patch

# Build
export RUSTFLAGS="-C debuginfo=0"
cargo build --workspace --release
```

## 4. Test (Optional)

```bash
cd "$SOURCE_ROOT/arrow-rs"
export RUST_BACKTRACE=1
export RUSTFLAGS="-C debuginfo=0"
T="--test-threads=2"

# Phase 1 — Core buffers & schema
cargo test --no-fail-fast -p arrow-buffer --all-features -- $T
cargo test --no-fail-fast -p arrow-schema --all-features -- $T

# Phase 2 — Arrow data
cargo test --no-fail-fast -p arrow-data --all-features -- $T

# Phase 3 — Array types
cargo test --no-fail-fast -p arrow-array --all-features -- $T

# Phase 4 — Arithmetic
cargo test --no-fail-fast -p arrow-arith --all-features -- $T

# Phase 5 — IPC
cargo test --no-fail-fast -p arrow-ipc --all-features -- $T

# Phase 6 — Compute extensions
cargo test --no-fail-fast -p arrow-ord --all-features -- $T
cargo test --no-fail-fast -p arrow-select --all-features -- $T
cargo test --no-fail-fast -p arrow-string --all-features -- $T
cargo test --no-fail-fast -p arrow-row --all-features -- $T
cargo test --no-fail-fast -p arrow-cast --all-features -- $T

# Phase 7 — CSV / JSON
cargo test --no-fail-fast -p arrow-csv --all-features -- $T
cargo test --no-fail-fast -p arrow-json --all-features -- $T

# Phase 8 — Avro
cargo test --no-fail-fast -p arrow-avro -- $T

# Phase 9 — Flight
cargo test --no-fail-fast -p arrow-flight -- $T
cargo test --no-fail-fast -p arrow-flight --all-features -- $T

# Phase 10 — Parquet core
cargo test --no-fail-fast -p parquet -- $T
cargo test --no-fail-fast -p parquet --all-features -- $T

# Phase 11 — Parquet extensions + integration
cargo test --no-fail-fast -p parquet-variant -- $T
cargo test --no-fail-fast -p parquet-variant-json -- $T
cargo test --no-fail-fast -p parquet-variant-compute -- $T
cargo test --no-fail-fast -p parquet-geospatial -- $T
cargo test --no-fail-fast -p arrow-integration-test --all-features -- $T
cargo test --no-fail-fast -p arrow-integration-testing -- $T
cargo test --no-fail-fast -p arrow -- $T

# Phase 12 — Workspace members added since 59.2.0
cargo test --no-fail-fast -p arrow-cmp --all-features -- $T
cargo test --no-fail-fast -p arrow-array --features=ffi -- $T
cargo test --no-fail-fast -p parquet_derive -- $T
cargo test --no-fail-fast -p parquet_derive_test -- $T
```

## 5. Verification (Optional)

```bash
cd "$SOURCE_ROOT/arrow-rs"
# Confirm the workspace compiled successfully
ls target/release/
```

To use Arrow RS as a Cargo dependency in your own project:

```toml
[dependencies]
arrow = { version = "60.2.0", features = ["..."] }
```

## Notes

_This s390x port was completed using AI-assisted tooling with [IBM Bob v2.3.0](https://www.ibm.com/products/bob)._

## References:

- https://github.com/apache/arrow-rs/blob/main/CONTRIBUTING.md#developers-guide-to-arrow-rust
