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

**blast2go**

https://www.blast2go.com/local-blast2go-database-installation