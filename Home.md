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

# Clang-format with CLion
You can use External Tools in CLion.

Go to File->Settings->Tools->External Tools and click on the plus sign.

A window should pop up. Use a name of your choice.

For the Tool settings tab I'm using this configuration:

Program: clang-format-3.7 (you should use the name of your executable here)

Parameters: -i $FileName$

Working directory: $FileDir$

Now, with your file open, you can go to Tools->External tools and run the config above. It basically calls clang-format and does inplace formatting.

You can also set a custom keymap to it, just search the name of your external tool in the Settings menu.