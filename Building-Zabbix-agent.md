# Building Zabbix agent

Below versions of [Zabbix](https://www.zabbix.com/) agent are available in respective distributions at the time of creation of these build instructions:

*   RHEL 8.10 has `7.0.26`
*   RHEL (9.6, 9.7, 9.8, 10.0, 10.1, 10.2) have `7.0.28`
*   SLES 15 SP7 has `6.0.33`
*   SLES 16 has `6.0.36`
*   Ubuntu 22.04 has `5.0.17`

**Note:** Ubuntu 24.04 does not provide a `zabbix-agent` package in its default repositories at the time of creation of these build instructions.

The instructions provided below specify the steps to build Zabbix agent version 7.0.31 on Linux on IBM Z for following distributions:
*    RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
*    SLES (15 SP7, 16)
*    Ubuntu (22.04, 24.04)

### **_General Notes:_**

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build using script

If you want to build Zabbix agent using manual steps, go to STEP 2.

Use the following commands to build Zabbix agent using the [build script](https://github.com/linux-on-ibm-z/scripts/tree/master/Zabbix/7.0.31). Please make sure you have `wget` installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Zabbix/7.0.31/build_zabbixagent.sh

# Build zabbix agent
bash build_zabbixagent.sh
```

## 2. Install dependencies

  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```
* RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
  
  ```
  sudo yum install -y tar wget make gcc pcre2-devel
  ```
  
* SLES (15 SP7, 16)

  ```
  sudo zypper install -y tar wget make gcc awk pcre2-devel
  ```    

* Ubuntu (22.04, 24.04)

  ```
  sudo apt-get update
  sudo apt-get -y install tar wget make gcc libpcre2-dev
  ```  

## 3. Download and install Zabbix agent  

 * Download Zabbix agent

    ```
    cd $SOURCE_ROOT
    wget https://cdn.zabbix.com/zabbix/sources/stable/7.0/zabbix-7.0.31.tar.gz
    tar -xzf zabbix-7.0.31.tar.gz
    ```

 * Install Zabbix agent

    ```
    cd $SOURCE_ROOT/zabbix-7.0.31
    export CFLAGS="-std=gnu99"
    # Required for RHEL 9.x and RHEL 10.x
    export LDFLAGS="-L/usr/lib64/mysql"
    ./configure --enable-agent --with-libpcre2
    make -j$(nproc)
    sudo make install
    ```


## 4. Start Zabbix agent (Optional)
Follow the official guide given [here](https://www.zabbix.com/documentation/7.0/en/manual/concepts/agent) to verify the installation.

## References:
- https://www.zabbix.com/documentation/7.0/manual/installation
