
* [下载openssl](https://www.openssl.org/source/)
* `tar -zxvf openssl-1.xx.xx.tar.gz -C /tmp/`   **_解压openssl 至 /tmp/ 目录下_**
* `cd openssl-1.xx.xx/`
* `./config  --prefix=/usr/lib --openssldir=/usr/lib/ssl`
* `make`
* `make install`
* `./config shared --prefix=/usr/lib --openssldir=/usr/lib/ssl`
* `make clean`
* `make`
* `make install`
* `openssl version -a` **查看版本号**
* `openssl: error while loading shared libraries: libcrypto.so.1.1: cannot open shared object file: No such file or directory` **若报此错，这是由于openssl库的位置不正确造成的，则执行以下命令**
* `ln -s /usr/local/lib/libssl.so.1.1 /usr/lib/libssl.so.1.1`
* `ln -s /usr/local/lib/libcrypto.so.1.1 /usr/lib/libcrypto.so.1.1`