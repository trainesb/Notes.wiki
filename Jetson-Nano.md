[Jetson-Inference](https://github.com/trainesb/Notes/wiki/Jetson-Inference)

# Rotate Display (Landscape/Portrait)
```
export DISPLAY=:1
xrandr -o left
# Alternately, without setting DISPLAY in the environment:
DISPLAY=:1 xrandr -o left
```

# Setup
## 1. Setup Swapfile:
```
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
sudo swapon --show
sudo cp /etc/fstab /etc/fstab.bak
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

## 2. Lock Jetson Nano in Max Frequency & Power ModeL
```
sudo jetson_clocks
sudo nvpmodel -m 0
```

## 3. Install Tensorflow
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

## 4. Set Python3 As Default:
```
echo "export PATH=$PATH:/$HOME/.local/bin" >> ~/.bashrc
echo "alias python=python3" >> ~/.bashrc
echo "alias pip=pip3" >> ~/.bashrc
source ~/.bashrc
```

## 5. Adding CUDA To PATH
```
echo "export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}" >> ~/.bashrc
echo "export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}" >> ~/.bashrc
source ~/.bashrc
nvcc -V
```

## 6. Install Protobuf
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

## 7. Install nodejs and npm:
```
wget https://nodejs.org/dist/v12.13.0/node-v12.13.0-linux-arm64.tar.xz
tar -xJf node-v12.13.0-linux-arm64.tar.xz
cd node-v12.13.0-linux-arm64
sudo cp -R * /usr/local/
node -v
npm -v
```

# Install Tensorflow Object Detection

```
git clone https://github.com/tensorflow/models.git
sudo apt-get install -qq protobuf-compiler python-pil python-lxml python-tk
pip install -q Cython contextlib2 pillow lxml matplotlib
pip install -q pycocotools
cd /models/research
protoc object_detection/protos/*.proto --python_out=.
```

## In python Files:
```
import os
import sys
os.environ['PYTHONPATH'] += ':/content/models/research/:/content/models/research/slim/'
sys.path.append("/content/models/research/slim/")
```