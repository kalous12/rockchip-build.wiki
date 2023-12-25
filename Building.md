## 系统需求：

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

## 系统构建

构建前请完成环境的构建

### rk3568 - debian12系统构建

To checkout the source and build:

```
git clone https://github.com/kalous12/rockchip-build.git 
cd rockchip-build
sudo ./build.sh --board=lubancat2
```

### rk3588 - debian12系统构建

To checkout the source and build:

```
git clone https://github.com/kalous12/rockchip-build.git
cd rockchip-build
sudo ./build.sh --board=lubancat4
```

结果生成到 /images 中


