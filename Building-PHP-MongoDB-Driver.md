# Building the PHP Driver for MongoDB
Below versions of PHP Driver for MongoDB are available in respective distributions at the time of creation of these build instructions:

* RHEL (9.6, 9.8) have `1.20.1`
* RHEL (10.0, 10.2) have `2.5.7`
* Ubuntu 22.04 has `1.12.0`
* Ubuntu 24.04 has `1.15.0`

The instructions provided below specify the steps to build [PHP Driver for MongoDB](https://www.mongodb.com/docs/drivers/php/) version 2.5.10 on Linux on IBM Z for following distributions:

* RHEL (8.10, 9.6, 9.8, 10.0, 10.2)
* SLES (15 SP7, 16)
* Ubuntu (22.04, 24.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified ._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
## 1. Build and Install PHP driver for MongoDB
### 1.1. Install dependencies
```bash
export SOURCE_ROOT=/<source_root>/
```

* RHEL 8.10

  ```bash
  sudo yum install -y cyrus-sasl-devel gcc make openssl-devel pkgconfig compat-openssl10 wget diffutils
  ```

* RHEL (9.6, 9.8)

  ```bash
  sudo yum install -y cyrus-sasl-devel gcc make openssl-devel pkgconfig wget diffutils
  ```

* RHEL (10.0, 10.2)

  ```bash
  sudo yum install -y cyrus-sasl-devel gcc make openssl-devel pkgconfig wget diffutils php php-devel php-pear
  ```

* SLES (15 SP7, 16)
  ```bash
  sudo zypper install -y cyrus-sasl-devel gcc libopenssl-devel make php8 php8-devel php8-pecl pkg-config which gawk findutils
  ```

* Ubuntu (22.04, 24.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y libsasl2-dev libssl-dev php php-dev pkg-config
  ```
### 1.2. Build and Install PHP (Only for RHEL 8.x, 9.x)
```
cd $SOURCE_ROOT
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/PHP/8.5.12/build_php.sh
bash build_php.sh -y
wget -O go-pear.phar https://raw.githubusercontent.com/pear/pearweb_phars/v1.10.26/go-pear.phar
sudo env PATH=$PATH php go-pear.phar
```

### 1.3. Install MongoDB PHP driver
  * RHEL 8.x, 9.x

    ```bash
    sudo env PATH=$PATH pecl install mongodb-2.5.10
    ```

  * Other distros

    ```bash
    sudo pecl install mongodb-2.5.10
    ```
  _**Notes:**_
  * You may also use `sudo env PATH=$PATH <command>` if any command fails with `command not found` error.
  * If you encounter this error: `Connection to 'pecl.php.net:443' failed: Unable to find the socket transport "ssl"`,
    please run this command prior to running pecl:
    ```bash
    sudo sed -i 's|$PHP -C -n -q |$PHP -C -q |' `which pecl`
    ```
  * The MongoDB PHP driver requires libbson and libmongoc, so it will use bundled versions (2.5.9) of the libraries, if they aren't present.
### 1.4. Enable PHP extension
```bash
sudo cp /usr/local/lib/php.ini-development /usr/local/lib/php.ini (only on Rhel 8.x and 9.x)
echo -e "\n; MongoDB PHP driver\nextension=mongodb.so" | sudo tee -a /usr/local/lib/php.ini (only on rhel 8.x and 9.x)
echo -e "\n; MongoDB PHP driver\nextension=mongodb.so" | sudo tee -a `php --ini | grep "Loaded Configuration" | sed -e "s|.*:\s*||"` (for other distros)
```
## 2. Testing (Optional)
To validate the installation, refer [here](https://www.mongodb.com/docs/php-library/current/).

## References:

- [https://docs.mongodb.com/ecosystem/drivers/php/](https://docs.mongodb.com/ecosystem/drivers/php)
- [https://secure.php.net/manual/en/set.mongodb.php](https://secure.php.net/manual/en/set.mongodb.php)
- [https://github.com/mongodb/mongo-php-driver](https://github.com/mongodb/mongo-php-driver)
