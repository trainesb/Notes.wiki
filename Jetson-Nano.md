# Setup

## Adding CUDA To PATH
- At the bottom of `~/.bashrc` add the following:
```
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```
- Update `~/.bashrc`:
`source ~/.bashrc`
- Test With: `nvcc -V`

## Install Tensorflow
```
sudo apt update
sudo apt install libhdf5-serial-dev hdf5-tools libhdf5-dev 
sudo apt install zlib1g-dev zip libjpeg8-dev liblapack-dev libblas-dev gfortran
sudo apt install python3-pip
sudo pip3 install -U pip testresources setuptools==49.6.0 
sudo pip3 install -U numpy==1.16.1 future==0.18.2 mock==3.0.5 h5py==2.10.0 keras_preprocessing==1.1.1
sudo pip3 install -U keras_applications==1.0.8 gast==0.2.2 futures protobuf pybind11
sudo pip3 install --pre --extra-index-url https://developer.download.nvidia.com/compute/redist/jp/v44 tensorflow
```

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