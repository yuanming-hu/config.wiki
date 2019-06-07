# Mac OS X
brew install cmake git python3 

# Ubuntu
```
sudo apt-get install git htop tmux tree gitk meld cmake build-essential g++ gcc alien dpkg-dev debhelper freeglut3-dev linux-headers-generic vim openssh* autossh ffmpeg vlc browser-plugin-vlc python3-tk trash-cli python3-pip libopenmpi-dev nfs-common

sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install gcc-6 g++-6

mkdir ~/repos
cd ~/repos
git clone https://github.com/yuanming-hu/config
cp config/.* ~/

echo "alias p=python3" | tee ~/.bashrc
source ~/.bashrc

sudo pip install numpy future futures watchdog Pillow scipy pybind11 matplotlib opencv-python scikit-image

sudo pip3 install scipy opencv-python PyQt5 matplotlib pybind11 python3-tk
```

# Arch
```
sudo pacman -S make cmake htop tmux tree gitk meld intel-tbb embree openssh g++ gcc ffmpeg trash-cli mlocate tk
```