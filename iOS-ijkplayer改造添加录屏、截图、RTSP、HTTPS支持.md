### 1、在GitHub上clone ijkplayer源码，切换分支到0.8.8

`$git clone https://github.com/Bilibili/ijkplayer.git ijkplayer-ios`

`//进入ijkplayer-ios`

`$cd ijkplayer-ios`

`//切换分支`

`$git checkout -B latest k0.8.8`

### 2、添加RTSP和HTTPS支持（以module-lite.sh为例）

`开启支持RTSP和HTTPS`

`开启支持RTSP,默认不支持RTSP,需要修改module-lite.sh内容,新增对应的协议,module-lite.sh是在config目录下`

`目录：~/config/module-lite.sh 将这一行：`

`export COMMON_FF_CFG_FLAGS="$COMMON_FF_CFG_FLAGS --disable-protocol=rtp"`

`修改为：`

`export COMMON_FF_CFG_FLAGS="$COMMON_FF_CFG_FLAGS --enable-protocol=rtp"`

`export COMMON_FF_CFG_FLAGS="$COMMON_FF_CFG_FLAGS --enable-demuxer=rtsp"`

`export COMMON_FF_CFG_FLAGS="$COMMON_FF_CFG_FLAGS --enable-protocol=tcp"`

`export COMMON_FF_CFG_FLAGS="$COMMON_FF_CFG_FLAGS --enable-decoder=mjpeg"`

`export COMMON_FF_CFG_FLAGS="$COMMON_FF_CFG_FLAGS --enable-demuxer=mjpeg"`

`export COMMON_FF_CFG_FLAGS="$COMMON_FF_CFG_FLAGS --enable-openssl"`

### 3、编译文件设置
注：可根据具体情况加载模块：
偏好更多的解码器/视频格式支持, 则链接module-default.sh
偏好打包出来的库体积更小 (默认格式支持), 则链接module-lite.sh
偏好打包出来的库体积更小 (包含HEVC支持), 则链接module-lite-hevc.sh

`//进入ijkplayer/config 目录`

`$ cd config`

`//移除module.sh文件`

`$ rm module.sh`

`//替换模块`

`$ ln -s module-lite.sh module.sh`

### 在 compile-ffmpeg.sh 中删除 armv7
最新的 Xcode 已经弱化了对 32 位的支持, 解决方法:

在 compile-ffmpeg.sh 中删除 armv7 , 修改如:

FF_ALL_ARCHS_IOS8_SDK="arm64 i386 x86_64"

### 编译ijkplayer
$ ./init-ios.sh

$ ./init-ios-openssl.sh （不需要https请忽略openssl）

//编译ffmpg 
//可能执行compile-ffmpeg.sh arm64会出错，如果是架构请检查编译器是否支持等。

$ cd ios 

$ ./compile-ffmpeg.sh clean

$ ./compile-openssl.sh all （不需要https请忽略openssl）

$ ./compile-ffmpeg.sh all