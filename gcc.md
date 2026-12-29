# gcc

## Installation
```
# apt
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository [-y] ppa:ubuntu-toolchain-r/test # sudo add-apt-repository ppa:ubuntu-toolchain-r/ppa -y
sudo apt update
sudo apt install gcc-13 g++-13 # sudo apt install build-essential
sudo apt purge gcc-13 g++-13
# dnf
dnf install -y gcc gcc-c++ gcc-toolset-13-gcc-c++
source /opt/rh/gcc-toolset-13/enable
```

```
gcc --version
g++ --version
make --version
```
