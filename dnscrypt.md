Welcome to the rpi3-package wiki!
## Building
```sh
$ mkdir ~/dnscrypt-proxy

$ wget https://github.com/jedisct1/libsodium/releases/download/1.0.16/libsodium-1.0.16.tar.gz
$ tar -zxf libsodium-1.0.16.tar.gz
$ cd libsodium-1.0.16/
$ ./configure --prefix=/usr
$ make
$ make install DESTDIR=~/dnscrypt-proxy

$ sudo ldconfig
$ wget https://github.com/jedisct1/dnscrypt-proxy/releases/download/2.0.0/dnscrypt-proxy-2.0.0.tar.bz2
$ tar xjf dnscrypt-proxy-2.0.0.tar.bz2
$ cd dnscrypt-proxy-2.0.0
$ ./configure --prefix=/usr
$ make
$ sudo make install
$ make install DESTDIR=~/dnscrypt-proxy
```
 
## Packaging
```sh
$ tree -F ~/dnscrypt-proxy/
~/dnscrypt-proxy/
├── DEBIAN/
│   ├── control
│   ├── postinst*
│   ├── postrm*
│   └── prerm*
├── lib/
│   └── systemd/
│       └── system/
│           └── dnscrypt-proxy.service
└── usr/
    ├── bin/
    │   └── hostip*
    ├── lib/
    │   ├── libsodium.so -> libsodium.so.18.1.0*
    │   ├── libsodium.so.18 -> libsodium.so.18.1.0*
    │   └── libsodium.so.18.1.0*
    ├── sbin/
    │   └── dnscrypt-proxy*
    └── share/
        ├── dnscrypt-proxy/
        │   ├── dnscrypt-resolvers.csv
        │   └── minisign.pub
        └── man/
            └── man8/
                ├── dnscrypt-proxy.8
                └── hostip.8

$ dpkg -b dnscrypt-proxy dnscrypt-proxy_2.0.0-1_armhf.deb
$ dpkg -i dnscrypt-proxy_2.0.0-1_armhf.deb
```