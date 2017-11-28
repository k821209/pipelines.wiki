**GPU mining**

https://github.com/tpruvot/ccminer

First, install Cuda toolkit and nVidia Driver, and type `nvidia-smi` to check if your card is detected.

Install dependencies
```sudo apt-get install libcurl4-openssl-dev libssl-dev libjansson-dev automake autotools-dev build-essential```

Ubuntu is now shipped with gcc 6 or 7 so please install gcc/g++ 5 and make it the default (required by the cuda toolkit)
```
sudo apt-get install gcc-5 g++-5
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 1
```

Then use the helper ./build.sh in ccminer source folder, edit configure.sh and the Makefile.am if required.
```
./build.sh
./ccminer --version
```

https://blockchain.info/ 같은데 가서 지갑을 열고 지갑 주소를 받는다. 

https://slushpool.com/help/get-started/getting_started 이런 마이닝 풀에가서 가입하고 지갑주소를 등록한다. 

마이닝 풀의 서버, 포트를 받고 

./ccminer -a sha256d -o stratum+tcp://sg.stratum.slushpool.com:3333 --user=k821209.worker1

이런식 실행을 한다. --user를 바꿔줘야 본인의 마이닝 풀 기여도를 올릴 수 있다. 

