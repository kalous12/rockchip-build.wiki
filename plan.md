# **plan**

## uboot
- [x] u-boot 自动识别设备id 选择不同的设备树启动设备
- [ ] u-boot 自动加载图片

## kernel
- [x] 5.10.160的内核适配lubancat-rk356x的设备树
- [ ] 添加鲁班猫4的设备树插件
- [ ] 添加rk356x的设备树插件
- [ ] rk356x红外遥控
- [ ] lubancat0n的网口问题


## rootfs
- [ ] 增加docker的使用
- [ ] 增加npu的例程
- [ ] 完整的移植ffmpeg到debian12中
- [ ] 添加rkisp的内容进去
- [ ] 增加jellyfish的使用
- [ ] 无线网卡nmtui适配
- [ ] 修复音频输出的问题
- [ ] 修复wifi无法使用nmtui上使用的问题
- [ ] debian12自动休眠，自动息屏问题
- [ ] 添加server版本
 
## script
- [ ] 增加docker构建，减少因为依赖环境的问题导致构建失败
- [ ] 优化构建顺序，使用配置文件选择性编译，减低构建失败的问题
- [ ] 添加server版本的构建
- [ ] 根文件适配其他存储系统启动(m2 u盘)
