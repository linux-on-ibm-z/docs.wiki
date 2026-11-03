# Building NGINX Ingress Controller

The instructions provided below specify the steps to build [NGINX Ingress Controller](https://github.com/kubernetes/ingress-nginx) version 1.15.1 on Linux on IBM Z for following distributions:

*    RHEL (8.10, 9.6, 10.0)
*    SLES (15 SP7, 16)
*    Ubuntu (22.04, 24.04)

#### Prerequisites:

*	Docker 19.03.0+ is required to build the NGINX Ingress Controller Docker image.
*	Docker packages are provided for Ubuntu, RHEL and SLES and  in their respective repositories. More information about Docker CE can be found [here](https://docs.docker.com/get-docker/).

#### General Notes:

* When following the steps below, please use a standard permission user unless otherwise specified.
* A directory `/<source_root>/` will be referenced in these instructions. This directory is temporary and writable, and you can place it anywhere you like.
* You may need to manage Docker as a non-root user to build the NGINX Ingress Controller. See [here](https://docs.docker.com/install/linux/linux-postinstall/) for instructions if needed.

_**Note:** When these build instructions were created, the NGINX Ingress Controller was verified with the following Docker versions: RHEL, SLES and Ubuntu : v29.1.3_  

### 1. Build using script

If you want to build NGINX Ingress Controller using manual steps, go to STEP 2.

Use the following commands to build NGINX Ingress Controller using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/NGINX-ingress-controller). Please make sure you have `wget` and `docker` installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/NGINX-ingress-controller/1.15.1/build_nginx-ingress-controller.sh

# Build nginx-ingress-controller
bash build_nginx-ingress-controller.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 5 for test execution. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### 2. Install dependencies

  ```bash
  export SOURCE_ROOT=/<source_root>/
  export PATCH_URL=https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/NGINX-ingress-controller/1.15.1/patch
  ```
*	RHEL (8.10, 9.6, 10.0)
	 ```bash
	 sudo yum install -y --allowerasing curl git make wget
	 ```

*	SLES (15 SP7, 16)
	 ```bash
	 sudo zypper install -y curl git make which wget
	 ```

*	Ubuntu (22.04, 24.04)
	 ```bash
	 sudo apt-get update
	 sudo apt-get install -y curl git make wget
	 ```

### 3. Install Go

 ```bash
 cd $SOURCE_ROOT
 wget https://go.dev/dl/go1.25.6.linux-s390x.tar.gz
 chmod ugo+r go1.25.6.linux-s390x.tar.gz
 sudo tar -C /usr/local -xzf go1.25.6.linux-s390x.tar.gz
 export PATH=/usr/local/go/bin:$PATH
 ```

### 4. Build NGINX Ingress Controller

* Set environment variables

	```bash
	export GOPATH=$(go env GOPATH)
	export NGINX_VERSION="2.2.9"
	export I_N_BUILDER_CONFIG="$GOPATH/src/k8s.io/ingress-nginx/buildx-config.toml"
	```

* Clone the `ingress-nginx` github repository.
	```bash
	cd $SOURCE_ROOT
	mkdir -p $GOPATH/src/k8s.io/
	cd $GOPATH/src/k8s.io/
	git clone -b controller-v1.15.1 https://github.com/kubernetes/ingress-nginx.git
	cd ingress-nginx/
	```

*	Apply the patch. This patch is used to build the `nginx-ingress-controller-s390x` docker image.

	```bash
	curl -sSL "$PATCH_URL/nginx_ingress_code_patch.diff" | git apply -
	```

* Create the local docker registry configuration file

	```bash
	cat << EOF > "${I_N_BUILDER_CONFIG}"
	[registry."localhost:5000"]
	http = true
	insecure = true
	EOF
	```

* Start the local docker registry

	```bash
    docker run -d -p 5000:5000 --restart always --name registry registry:2
	```

* Build nginx image
	
	```bash
	cd "$GOPATH/src/k8s.io/ingress-nginx/images/nginx/"
    make PLATFORMS="linux/s390x" REGISTRY="localhost:5000" I_N_BUILDER_CONFIG="${I_N_BUILDER_CONFIG}" push
	```

* Build test-runner image
	
	```bash
	cd "$GOPATH/src/k8s.io/ingress-nginx/images/test-runner/"
    make PLATFORMS="linux/s390x" REGISTRY="localhost:5000" BASE_IMAGE="localhost:5000/nginx:v${NGINX_VERSION}" I_N_BUILDER_CONFIG="${I_N_BUILDER_CONFIG}" push
	```

* Build NGINX Ingress Controller image

	```bash
	cd "$GOPATH/src/k8s.io/ingress-nginx/"
    make BASE_IMAGE="localhost:5000/nginx:v${NGINX_VERSION}" build image
	```

	After executing the above steps, these docker images should have been created:
	```bash
	us-central1-docker.pkg.dev/k8s-staging-images/ingress-nginx/controller:v1.15.1
	localhost:5000/e2e-test-runner:v2.2.9
	```

### 5. Testing (Optional)

```bash
cd $GOPATH/src/k8s.io/ingress-nginx/
make E2E_IMAGE="localhost:5000/e2e-test-runner:v${NGINX_VERSION}" test
make E2E_IMAGE="localhost:5000/e2e-test-runner:v${NGINX_VERSION}" lua-test
```

### References:
-	[NGINX Ingress Controller GitHub](https://github.com/kubernetes/ingress-nginx)
-	[Installation guide](https://kubernetes.github.io/ingress-nginx/deploy/)
