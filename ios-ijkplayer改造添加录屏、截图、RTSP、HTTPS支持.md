1、在GitHub上clone ijkplayer源码，切换分支到0.8.8

`$git clone https://github.com/Bilibili/ijkplayer.git ijkplayer-ios`

`//进入ijkplayer-ios`

`$cd ijkplayer-ios`

`//切换分支`

`$git checkout -B latest k0.8.8`

2、添加RTSP和HTTPS支持（以module-lite.sh为例）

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