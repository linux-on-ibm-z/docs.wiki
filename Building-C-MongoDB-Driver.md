# Building MongoDB C Driver

Below versions of MongoDB C Driver are available in respective distributions at the time creation of these build instructions:

*	RHEL (8.10, 9.6, 9.7, 9.8) have `1.30.11`
*	RHEL (10.0, 10.1, 10.2) have `2.5.4`
*	Ubuntu 22.04 has `1.21.0`
*	Ubuntu 24.04 has `1.26.0`


_**Note:** The instructions provided below specify the steps to build [MongoDB C Driver](https://mongoc.org/) version 2.5.5 on Linux on IBM Z for following distributions:_
*	Ubuntu (22.04, 24.04)
*	RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
MongoDB C Driver can be installed with Package Manager as mentioned [here](https://www.mongodb.com/docs/languages/c/c-driver/current/libmongoc/ref/packages/#package-installation-reference)
## 1. Install MongoDB C Driver
### 1.1. Install dependencies
  ```
  export SOURCE_ROOT=/<source_root>/
  ``` 
* Ubuntu (22.04, 24.04)
  ```
  sudo apt-get update
  sudo apt-get install -y cmake gcc libsasl2-dev libssl-dev make pkg-config tar wget curl
  ```

* RHEL (8.10, 9.6, 9.7, 9.8, 10.0, 10.1, 10.2)
  ```
  sudo yum install -y cmake gcc openssl-devel cyrus-sasl-devel make pkg-config tar wget curl diffutils
  ```

### 1.2. Configure, build and install the MongoDB C Driver
```shell
cd $SOURCE_ROOT
wget https://github.com/mongodb/mongo-c-driver/archive/refs/tags/2.5.5.tar.gz
tar -xzf 2.5.5.tar.gz
cd mongo-c-driver-2.5.5
mkdir cmake-build
cd cmake-build
cmake -D BUILD_VERSION="2.5.5" ..
make
sudo make install
sudo ldconfig
```
## 2. Basic validation test (Optional)
The example code given below is used to perform a basic test to ensure that the MongoDB C Driver is working as expected, and can connect to, modify and query a MongoDB server.
Instructions to install MongoDB can be found on their official website [here](https://docs.mongodb.com/manual/installation/).
### 2.1. Start MongoDB
  To run this validation test, MongoDB must be running on the default port, 27017.
  The following commands are an example of how to start a MongoDB server and then connect to it with the client shell.
  Issue the following command to start mongod and to check if it is up, connect to it with the MongoDB shell.
  ```shell
  mongosh --host <hostname or IP address> --port 27017
  ```
The output should be similar to:
  ```shell
  Current Mongosh Log ID:	61e05ef9edddf3d8aac307aa
  Connecting to:		mongodb://<hostname or IP address>:27017/?directConnection=true&serverSelectionTimeoutMS=2000
  Using MongoDB:		5.0.2
  Using Mongosh:		1.0.6
  ...
  test>
  ```
### 2.2. The Test Code
  Create a file named `test.c` with the content shown below. This code connects to a MongoDB server, inserts some documents and then queries the database to read them back and display them.
  If you are connecting to a remote server then you need to substitute the `localhost` with the hostname or IP address of the MongoDB server.
  ```
#include <bson/bson.h>
#include <mongoc/mongoc.h>
#include <stdio.h>
const char* server="localhost";
const char* test_db="ibm_test_db";
const char* collection_name="mongodb_c_driver";
int main (int argc, char *argv[])
{
  mongoc_client_t *client;
  mongoc_collection_t *collection;
  mongoc_cursor_t *cursor;
  bson_error_t error;
  bson_oid_t oid;
  bson_t *doc, query;
  const bson_t *gotdoc;
  char *str;
  int i;
  char istr[2], server_addr[50];
  sprintf(server_addr, "mongodb://%s:27017/", server);
  mongoc_init ();
  client = mongoc_client_new (server_addr);
  collection = mongoc_client_get_collection (client, test_db, collection_name);
  if (!mongoc_collection_drop (collection, &error)) {
      printf ("%s\n", error.message);
  }
  doc = bson_new ();
  BSON_APPEND_UTF8 (doc, "company", "IBM");
  BSON_APPEND_UTF8 (doc, "project", "MongoDB Driver");
  BSON_APPEND_UTF8 (doc, "language", "C");
  BSON_APPEND_UTF8 (doc, "version", "2.5.5");
  if (!mongoc_collection_insert (collection, MONGOC_INSERT_NONE, doc, NULL, &error)) {
      printf ("%s\n", error.message);
  }
  bson_destroy (doc);
  for ( i = 0; i < 3; i++) {
      doc = bson_new ();
      sprintf (istr, "%d", i);
      BSON_APPEND_UTF8 (doc, "line", istr);
      if (!mongoc_collection_insert (collection, MONGOC_INSERT_NONE, doc, NULL, &error)) {
          printf ("%s\n", error.message);
      }
      bson_destroy (doc);
  }
  bson_init (&query);
  cursor = mongoc_collection_find_with_opts (collection, &query, NULL, NULL);
  while (mongoc_cursor_next (cursor, &gotdoc)) {
          str = bson_as_legacy_extended_json (gotdoc, NULL);
      fprintf (stdout, "%s\n", str);
      bson_free (str);
  }
  bson_destroy (&query);
  mongoc_cursor_destroy (cursor);
  mongoc_collection_destroy (collection);
  mongoc_client_destroy (client);
  return 0;
}
  ```
### 2.3. Execute
  Compile and run the test program by:
  ```
  export LD_LIBRARY_PATH=/usr/local/lib64                   # For RHEL
  export PKG_CONFIG_PATH=/usr/local/lib64/pkgconfig         # For RHEL
  gcc test.c -o test $(pkg-config --cflags --libs mongoc2)
  ./test
  ```
  The output should be similar to this (Object ID will vary):
  ```shell
{ "_id" : { "$oid" : "6985c15ad0a035a1150e11c2" }, "company" : "IBM", "project" : "MongoDB Driver", "language" : "C", "version" : "2.5.5" }
{ "_id" : { "$oid" : "6985c15ad0a035a1150e11c3" }, "line" : "0" }
{ "_id" : { "$oid" : "6985c15ad0a035a1150e11c4" }, "line" : "1" }
{ "_id" : { "$oid" : "6985c15ad0a035a1150e11c5" }, "line" : "2" }
  ```
  _**Note:**_ More examples can be found [here](https://www.mongodb.com/docs/languages/c/c-driver/current/libmongoc/tutorial/#starting-mongodb) on the official mongoc tutorial page.
## References:
* [MongoDB C Driver](http://mongoc.org/)
* [MongoDB C Driver Installation](https://www.mongodb.com/docs/languages/c/c-driver/current/)
