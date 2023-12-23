系统需求：

1. Ubuntu 20.04 or 22.04
2. 4G RAM
5. 30G 存储

To to set up the build environment, please use a Ubuntu 20.04 or 22.04 machine, then install the below packages:

```
sudo apt-get install -y build-essential gcc-aarch64-linux-gnu bison \
qemu-user-static qemu-system-arm qemu-efi u-boot-tools binfmt-support \
debootstrap flex libssl-dev bc rsync kmod cpio xz-utils fakeroot parted \
udev dosfstools uuid-runtime git-lfs device-tree-compiler python2 python3 \
python-is-python3 fdisk bc
```

And you need to install genimage

```
apt-get install pkg-config genext2fs libconfuse-dev 
git clone https://github.com/pengutronix/genimage.git
cd genimage
./autogen.sh
./configure CFLAGS='-g -O0' --prefix=/usr
make install 
which genimage
```
