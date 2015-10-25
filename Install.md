**ncurse**

룻이 없을때, 다운 받고 설치를 하긴하는데 컨피규레이션 할때 shared-library를 꼭 지정해줘야하고
make install DESTDIR=/my/path/ 
해줘야하며
export LIBRARY_PATH=/my/path/usr/lib/:$LIBRARY_PATH 
해줘야된다. LD_LIBRARY_PATH랑은 다른듯. 시퐁. 
```sh
$ ./configure --with-shared --with-termlib=tinfo
$ make install 
$ make install DESTDIR=~/ncurse/
```

**GCC**

http://stackoverflow.com/questions/9450394/how-to-install-gcc-from-scratch-with-gmp-mpfr-mpc-elf-without-shared-librari

stub error가 나면

./configure .... --disable-multilib

**openmpi**

```sh
wget https://www.open-mpi.org/software/ompi/v1.8/downloads/openmpi-1.8.1.tar.gz
sudo apt-get install libibnetdisc-dev
```
http://sysads.co.uk/2014/05/install-open-mpi-1-8-ubuntu-14-04-13-10/

*centos*

```sh
$ ../configure --prefix=/mpi/ --disable-dlopen
```

**bioperl**

```sh
apt-get clean
apt-get update
apt-get upgrade
apt-get install ssh screen
apt-get clean

apt-get update
apt-get install \
 lynx unzip zip ncftp gcc libc6-dev make mysql-server apache2 \
 perl libgd-gd2-perl libcgi-session-perl libclass-base-perl libexpat1-dev
#http://www.bioperl.org/wiki/Installing_BioPerl_on_Ubuntu_Server
```

```sh
$ cpan
> install Bundle::BioPerl
```
jbrowser 를 깔면 자동으로 깔아짐. 잘되있음

**Jupyter**

```sh
pip install --upgrade ipython
pip install jsonschema
```
R과 연동을 위해
https://github.com/takluyver/IRkernel

```coffee
sudo apt-get install libtool autoconf automake uuid-dev build-essential

git clone git://github.com/jedisct1/libsodium.git
cd libsodium
./autogen.sh
./configure && make check
sudo make install
sudo ldconfig
cd ..

git clone git://github.com/zeromq/libzmq.git
cd libzmq
./autogen.sh
./configure && make check
sudo make install
sudo ldconfig
cd ..

git clone git://github.com/zeromq/czmq.git
cd czmq
./autogen.sh
./configure && make check
sudo make install
sudo ldconfig
cd ..

git clone https://github.com/zeromq/cppzmq.git
cd cppzmq
sudo cp zmq.hpp /usr/local/include/ 
```

anaconda 에서 인스톨 하는 법

https://samrelton.wordpress.com/2015/07/02/rconda/

**blast2go**

https://www.blast2go.com/local-blast2go-database-installation