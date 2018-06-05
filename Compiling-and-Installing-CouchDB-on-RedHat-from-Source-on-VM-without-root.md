## Prerequisites

### Compiling and Installing Erlang (R14B01) on dev.cceh.uni-koeln.de

in:
/var/local/playground/preisausschreiben/otp_src_R14B01 

./configure -prefix=/var/local/couchdb/

make

make install

### Downloading, Compiling and Installing cURL (7.20.1)

wget http://curl.haxx.se/download/curl-7.20.1.tar.gz

tar -xzf curl-7.20.1.tar.gz
cd curl-7.20.1

./configure –prefix=/var/local/couchdb/

make
make install

curl-config is now found in:
/var/local/couchdb/bin

### Configuring, Compiling and Installing Mozilla SpiderMonkey (js185-1.0.0) from source/no root

http://ftp.mozilla.org/pub/js/js185-1.0.0.tar.gz

./configure –prefix=/var/local/couchdb/

make

make install

### Configuring, Compiling and Installing CouchDB (1.6.1) from source, no root

ERL=/var/local/couchdb/bin/erl ERLC=/var/local/couchdb/bin/erlc ./configure --with-erlang=/var/local/couchdb/lib/erlang/usr/include/ --with-js-include=/var/local/couchdb/include/js/ --with-js-lib=/var/local/couchdb/lib/ CURL_CONFIG=/var/local/couchdb/bin/curl-config –prefix=/var/local/couchdb/

make

make install