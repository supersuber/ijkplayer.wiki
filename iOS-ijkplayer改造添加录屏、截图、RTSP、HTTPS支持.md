### 在GitHub上clone ijkplayer源码，切换分支到0.8.8

`$git clone https://github.com/Bilibili/ijkplayer.git ijkplayer-ios`

`//进入ijkplayer-ios`

`$cd ijkplayer-ios`

`//切换分支`

`$git checkout -B latest k0.8.8`

### 添加RTSP和HTTPS支持（以module-lite.sh为例）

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

### 编译文件设置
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

### 打开 IJKMediaDemo 项目
`open IJKMediaDemo/IJKMediaDemo.xcodeproj`

也可以手动用 Xcode 打开 ios 目录下的 IJKMediaDemo 项目.

command + B Build一下发现报出以下错误：

Undefined symbols for architecture arm64:
  "_ERR_error_string", referenced from:
      _OUTLINED_FUNCTION_2 in IJKMediaFramework(tls_openssl.o)
  "_SSL_shutdown", referenced from:
      _tls_close in IJKMediaFramework(tls_openssl.o)
  "_SSL_write", referenced from:
      _tls_write in IJKMediaFramework(tls_openssl.o)

![](https://upload-images.jianshu.io/upload_images/2025463-ebdf07319976676c.png?imageMogr2/auto-orient/strip|imageView2/2/format/webp)

出错原因是因为既然添加了https的支持，需要把依赖的openssl库给关联进来。解决办法：
IJKMediaDemo->IJKMediaPlayer.xcodeproj->Classes->IJKFFMoviePlayerController->ffmpeg->lib
按照上面的可以看到该文件夹，然后鼠标右击delete -> Remove References.
接下来，重新把ffmpeg编译的库静态.a文件和include中的头文件拖进来，找到ijkplayer-ios存放的目录

然后进入到ijkplayer-ios下的ios/build/universal，可以看到include和lib两个文件夹，然后把他们拖到IJKMediaDemo刚才的位置中：
IJKMediaDemo->IJKMediaPlayer.xcodeproj->Classes->IJKFFMoviePlayerController->ffmpeg

![](https://upload-images.jianshu.io/upload_images/2025463-0c57d2f5ee17e0bb.png?imageMogr2/auto-orient/strip|imageView2/2/w/1200/format/webp)
![](https://upload-images.jianshu.io/upload_images/2025463-a1202f529640b4b5.png?imageMogr2/auto-orient/strip|imageView2/2/w/1200/format/webp)
![](https://upload-images.jianshu.io/upload_images/2025463-77627ff695b4e659.png?imageMogr2/auto-orient/strip|imageView2/2/w/1200/format/webp)

### ijkplayer-iOS播放rtsp流卡死
使用ijkplayer播放rtsp流，播放一小段时间就会卡死，暂停了，但是程序并不崩溃。
解决办法：

`ijkplayer-ios/ijkmedia/ijkplayer/ff_ffplay.c`

方法packet_queue_get_or_buffering，注释掉以下两行：

`if (q->is_buffer_indicator && !*finished)`

   `ffp_toggle_buffering(ffp, 1);`

![](https://www.pianshen.com/images/77/2a5a3d9ed12d49cf00bd62bb7d8e58d5.JPEG)
进入到到ios/文件夹之后重新编译库
执行

`./compile-ffmpeg.sh clean`

`./compile-ffmpeg.sh all`

原因是因为在播放的时候ffmpeg会暂停播放，但是不会在重新播放了，修改完这个之后重新打开ijkplayerDemo就可以持续不中断的播放rtsp流了。

### ”551 Option not supported”问题
`//如果是rtsp协议，可以优先用tcp(默认是用udp)`

`[options setFormatOptionValue:@"tcp" forKey:@"rtsp_transport"];`

### 截图实现
iOS算是比较简单的有实例方法可以调用获取到一个UIImage,但是方法藏的比较深

`UIImage *saveImage = [self.player thumbnailImageAtCurrentTime];`