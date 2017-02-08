Before you can setup C/C++ compile environment for cross-compile, you must complete setup for compiling amd64 (described in section 1 above).
### Add `dev` component from ReadyNAS repository
By adding the `dev` component, you can get the latest cross-compiler package from our ReadyNAS repository. You need to adjust version number (6.0.2 in below example) based on the currently implemented ReadyNAS OS version. Don't forget to update.

```
$ sudo sed -i '/^.*package\s/readynasos/ s/$/ dev/' /chroot/wheezy/etc/apt/sources.list.d/readynas.list
$ schroot -c R6 sudo -- apt-get update
```
### Install key
You must install the NETGEAR key before you can install the cross-compiler.

```
$ wget http://apt.readynas.com/packages/pub.gpg -O- | schroot -c R6 sudo -- apt-key add -
```
### Install cross-compiler
```
$ schroot -c R6 sudo -- apt-get install \
  gcc-4.7-arm-linux-gnueabi g++-4.7-arm-linux-gnueabi libtool-arm-linux-gnueabi xapt
```
### Generate cross-compiled packages
In this step, create the cross-compiled packages that your application requires. Below is just an example of how to build `libc`, `libxml2`, and `libsqlite3`. Build as needed.

```
$ schroot -c R6 sudo -- xapt -m -a armel \
  libc6-dev libxml2-dev libsqlite3-dev libsystemd-daemon-dev
```
### Cross Compile
If your Makefile is standard, set `CC`, `CXX`, `STRIP`, `LIBTOOL`, `LDFLAGS`, and `PKG_CONFIG_PATH` as below. Please note that the `-p` option is used with `schroot` to preserve environment variables.

```
$ CC=arm-linux-gnueabi-gcc-4.7 \
  CXX=arm-linux-gnueabi-g++-4.7 \
  STRIP=arm-linux-gnueabi-strip \
  LIBTOOL=/usr/arm-linux-gnueabi/bin/libtool \
  LDFLAGS=-L/usr/arm-linux-gnueabi/lib \
  PKG_CONFIG_PATH=/usr/arm-linux-gnueabi/lib/pkgconfig \
  ARCH=arm \
  schroot -p -c R6 make -- all
```
