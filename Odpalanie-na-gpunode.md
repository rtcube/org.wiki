```sh
git clone https://github.com/rtcube/rtcube.git
cd rtcube/
git submodule update --init
make gcc
nano Makefile # uncomment CXX=LD_LIBRARY_PATH=./gcc/usr/lib ./gcc/usr/bin/g++ -static
make
```