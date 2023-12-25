# Rockchip-build

## 前言

### 目的
----

1. 野火鲁班猫官方推荐的固件是 debian10 和 debian11 , 目前对于debian12来说有点老旧，因此，选用了debian12作为的根文件系统。
2. rk356x对于的内核版本是4.19.232 比较老旧，目前rk正在维护的内核是5.10 和 6.1 为了兼顾稳定，所以选用了5.10作为系统的内核。
3. 由于鲁班猫烧录镜像后会有第一次启动的过程，这个过程被打断了，系统就要重新烧录才能正常使用了，如果说供电不足的话也会导致第一启动，为了解决这个问题，我在uboot适配了多板卡公用一个系统的功能，在uboot启动时自动根据设备id的不同选择对应的设备树，而且修改起来非常简单，只需要修改boot分区中的一个boot script脚本即可
4. 鲁班猫官方推荐的固件中，并不带有支持rkmpp的ffmpeg，使用ffmpeg时无法使用他的硬件加速功能，所以，我这边就暂时移植了一个支持rkmpp的ffmpeg，由于时间问题，里面的一些依赖问题还存在一点问题，但是经测试也是能用了rkmpp的硬件加速。
5. 关于gpu部分，野火官方用的是libmali，个人觉得libmali不是很喜欢，然后新系统中使用的是开源的mesa，rk356x和rk3588上面使用的是不一样的，但是也没有影响他们的正常使用。
6. 关于系统部分的话，boot目录使用fat格式，为的是在sd卡烧录中可以修改sd卡中的内容，从而修改自己的更改

### 问题
----
1. 目前wifi还有问题，没办法直接用nmtui，ow没有网口，相当于0w不能直接用
2. 猫0n的网口还存在问题，设备树还待调整，0n的朋友要等等才能用
3. 系统构建还需要调整，一开始是以lubancat2为目的做的，编译流程还需要优化
4. 红外遥控目前还没法使用，设备树存在点问题，所以先把该功能屏蔽了
5. ffmpeg目前还存在一点点问题，但是也能调用mpp进行加速，但是还是会存在一点点的问题，大体不影响使用
6. debian12 使用的默认功耗管理，五分钟不到桌面会息屏，十分钟不动桌面会进入待机。该功能需要到设置里面配置，目前没时间调
7. 目前只发布了带桌面的系统，不带桌面的系统需要后续优化编译脚本后再重新推出
8. rk356x的gpu目前还没有默认配置为最大频率，使用的是自动频率
9. 音频输出目前还有点问题，hdmi暂时没办法输出声音，耳机接口需要使用alsamixer配置才能正常输出音频
10. u-boot启动加载图片的功能暂时没法实现



## 环境构建
点击下面链接跳转
* [Building](https://github.com/kalous12/rockchip-build/wiki/Building)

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

## 镜像烧录
加急编写中....
### windows平台上SD卡烧录

1. 需要准备一张大于8G的内存卡
2. sd卡镜像烧录工具（推荐 rufus, balenaEtcher, Win32DiskImager）
3. 镜像（rk356x 和 rk3588的镜像是不一样的）

我这边使用rufus烧录工具 和 rk356x镜像作为示范

1. 先把镜像下载
2. 解压镜像
3. 打开rufus
   
----

![rufus-1](picture/sd-burn/rufus-1.png "rufus-1")

4. 选择镜像
   
---

![rufus-2](picture/sd-burn/rufus-2.png "rufus-2")

5. 下载镜像
   
---

![rufus-3](picture/sd-burn/rufus-3.png "rufus-3")

6. 烧录成功
----
烧录成功后就可以看到下面的情况(sd卡被格式化成两个分区，分区1是BOOT分区，能正常打开，分区2是文件系统分区不能直接打开)

![file](picture/sd-burn/file.png "file")


7. boot分区内容物如下
-----




### windows平台上emmc烧录

----

1. 需要准备一个大于或等于8G的emmc的鲁班猫板卡
2. 瑞芯微的驱动和瑞芯微的烧录工具
3. 镜像（rk356x 和 rk3588的镜像是不一样的）

操作方法

1. 先把镜像下载
2. 解压镜像
3. 打开``DriverAssitant_v5.11.zip``软件，先卸载驱动

![DriverAssitant-1](picture/emmc-burn/DriverAssitant-1.png "DriverAssitant-1")

4. 然后重新安装驱动

![DriverAssitant-2](picture/emmc-burn/DriverAssitant-2.png "DriverAssitant-2")

5. 让板子进入maskrom模式 （如果不懂，去鲁班猫快速使用手册中烧录镜像的章节中学习）
6. 下载并解压``RKDevTool_v3.15_for_window.zip``

![emmc-burn-1](picture/emmc-burn/emmc-burn-1.png "emmc-burn-1")

7. 选取对应的文件（miniloader）
   
![emmc-burn-2](picture/emmc-burn/emmc-burn-2.png "emmc-burn-2")

8. 选取镜像

![emmc-burn-3](picture/emmc-burn/emmc-burn-3.png "emmc-burn-3")
   
9.  点击``执行``进行烧录

> 如果烧录不成功可以重复尝试

## 系统演示

### 系统使用
-----

> root用户
>
> 用户名：root
> 
> 密码：root

----

> cat用户
>
> 用户名：cat
> 
> 密码：temppwd




### 桌面系统演示
----
1. 锁屏解锁演示
2. 窗口拖动演示
3. 终端演示
4. 文档功能演示
5. 浏览器功能演示
6. ffmpeg演示
7. DDnet游戏展示

## 跑分测试

### rk356x - gpu跑分
---

```
=======================================================
    glmark2 2023.01
=======================================================
    OpenGL Information
    GL_VENDOR:      Panfrost
    GL_RENDERER:    Mali-G52 r1 (Panfrost)
    GL_VERSION:     3.1 Mesa 22.3.6
    Surface Config: buf=32 r=8 g=8 b=8 a=8 depth=24 stencil=0 samples=0
    Surface Size:   800x600 windowed
=======================================================
[build] use-vbo=false: FPS: 329 FrameTime: 3.042 ms
[build] use-vbo=true: FPS: 431 FrameTime: 2.322 ms
[texture] texture-filter=nearest: FPS: 824 FrameTime: 1.215 ms
[texture] texture-filter=linear: FPS: 827 FrameTime: 1.210 ms
[texture] texture-filter=mipmap: FPS: 636 FrameTime: 1.573 ms
[shading] shading=gouraud: FPS: 286 FrameTime: 3.497 ms
[shading] shading=blinn-phong-inf: FPS: 287 FrameTime: 3.485 ms
[shading] shading=phong: FPS: 280 FrameTime: 3.575 ms
[shading] shading=cel: FPS: 281 FrameTime: 3.567 ms
[bump] bump-render=high-poly: FPS: 102 FrameTime: 9.830 ms
[bump] bump-render=normals: FPS: 688 FrameTime: 1.454 ms
[bump] bump-render=height: FPS: 690 FrameTime: 1.451 ms
[effect2d] kernel=0,1,0;1,-4,1;0,1,0;: FPS: 538 FrameTime: 1.860 ms
[effect2d] kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1;: FPS: 190 FrameTime: 5.264 ms
[pulsar] light=false:quads=5:texture=false: FPS: 547 FrameTime: 1.831 ms
[desktop] blur-radius=5:effect=blur:passes=1:separable=true:windows=4: FPS: 185 FrameTime: 5.414 ms
[desktop] effect=shadow:windows=4: FPS: 396 FrameTime: 2.526 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 46 FrameTime: 21.897 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata: FPS: 46 FrameTime: 21.820 ms
[buffer] columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 53 FrameTime: 19.060 ms
[ideas] speed=duration: FPS: 244 FrameTime: 4.103 ms
[jellyfish] <default>: FPS: 353 FrameTime: 2.833 ms
[terrain] <default>: FPS: 24 FrameTime: 42.108 ms
[shadow] <default>: FPS: 191 FrameTime: 5.241 ms
[refract] <default>: FPS: 26 FrameTime: 39.653 ms
[conditionals] fragment-steps=0:vertex-steps=0: FPS: 640 FrameTime: 1.564 ms
[conditionals] fragment-steps=5:vertex-steps=0: FPS: 625 FrameTime: 1.602 ms
[conditionals] fragment-steps=0:vertex-steps=5: FPS: 620 FrameTime: 1.615 ms
[function] fragment-complexity=low:fragment-steps=5: FPS: 623 FrameTime: 1.606 ms
[function] fragment-complexity=medium:fragment-steps=5: FPS: 560 FrameTime: 1.786 ms
[loop] fragment-loop=false:fragment-steps=5:vertex-steps=5: FPS: 652 FrameTime: 1.535 ms
[loop] fragment-steps=5:fragment-uniform=false:vertex-steps=5: FPS: 463 FrameTime: 2.164 ms
[loop] fragment-steps=5:fragment-uniform=true:vertex-steps=5: FPS: 456 FrameTime: 2.195 ms
=======================================================
                                  glmark2 Score: 397 
=======================================================

```

## 未来计划
---

* [Plan](https://github.com/kalous12/rockchip-build/wiki/plan)

## 寄语

有点忙，如果有朋友有空的话，可以与我一起去完善这个系统
