# Setup

## Install Protobuf
```
sudo apt-get install autoconf automake libtool curl make g++ unzip
wget https://github.com/google/protobuf/releases/download/v3.5.0/protobuf-cpp-3.5.0.tar.gz
tar -xvf protobuf-cpp-3.5.0.tar.gz
cd protobuf-3.5.0
./autogen.sh
./configure
make
make check
sudo make install
sudo ldconfig
```

## Rotate Display (Landscape/Portrait)
```
export DISPLAY=:1
xrandr -o left
# Alternately, without setting DISPLAY in the environment:
DISPLAY=:1 xrandr -o left
```