Welcome to the tensorflow-gpu-install-ubuntu-16.04 wiki!
Commands:
```
sudo nano  /etc/modprobe.d/nouveau.conf 

lsmod | grep nouveau
lsmod | grep nvidia

apt-cache policy cuda
dpkg-query -L cuda | grep nvid
lspci | grep -i nvidia
dpkg -l | grep nvidia
nvidia-smi

/usr/lib/nvidia-384/
/usr/lib/nvidia-*/

/usr/local/cuda
/usr/local/cuda-9.0/bin/
/usr/local/cuda-9.1/bin/

/boot/grub/grub.cfg
```

Useful links:

- https://devtalk.nvidia.com/default/topic/1000340/cuda-setup-and-installation/-quot-nvidia-smi-has-failed-because-it-couldn-t-communicate-with-the-nvidia-driver-quot-ubuntu-16-04/2

- https://askubuntu.com/questions/481414/install-nvidia-driver-instead-of-nouveau
- http://www.linuxandubuntu.com/home/how-to-install-latest-nvidia-drivers-in-linux
    - https://launchpad.net/~graphics-drivers/+archive/ubuntu/ppa

- https://conda.io/miniconda.html
