```sh
apt-get install pciutils 
lspci |grep VGA
#http://www.yourownlinux.com/2015/04/how-to-install-nvidia-346-59-stable-graphics-drivers-in-linux.html
add-apt-repository -y ppa:xorg-edgers/ppa
apt-get update
apt-get install nvidia-346
#reboot 
sudo add-apt-repository -r ppa:xorg-edgers/ppa
wget http://developer.download.nvidia.com/compute/cuda/7.5/Prod/local_installers/cuda_7.5.18_linux.run #https://developer.nvidia.com/cuda-75-downloads-archive


```

