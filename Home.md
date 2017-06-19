## 金山云Android播放SDK说明
KSY MediaPlayer Android SDK是金山云推出的Android平台上的软件开发工具包（SDK），主要功能是播放直播或者点播流

## 功能特点
- [x] 接口定义与Android系统播放器[MediaPlayer](https://developer.android.com/reference/android/media/MediaPlayer.html)保持一致
- [x] 提供[KSYTextureView](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/KSYTextureView)控件
- [x] 支持直播秒开
- [x] 支持[直播追赶](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/bufferTimeMax)，降低主播和观众的延迟
- [x] 支持**RTMP**和**HTTP+FLV**直播方式
- [x] [点播库](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/LiveAndVod)支持多种格式(RMVB、AVI、MKV)
- [x] 支持软解和[MediaCodec硬解](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/hardwareDecode)
- [x] 支持[视频旋转(0/90/180/270度)](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/rotate)
- [x] 支持[播放截图](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/screenShot)
- [x] 支持[多种视频画面填充模式](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/scaleVideo)
- [x] 支持获取本地[视频信息与视频缩略图](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/androidProbeMediaInfo)
- [x] 支持获取[视频原始数据](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/rawVideoData)
- [x] 直播[播放镜像](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/PlayerMirror)
- [x] 支持音量调节，可静音播放
- [x] 支持后台播放
- [x] 支持H.265/HEVC播放

## 运行环境
* 最低支持Android系统版本：2.3
* 支持CPU架构：armv5/armv7a/arm64/x86/x86_64

## 快速集成
### 下载工程
可从github下载SDK和相应的demo，地址如下：

[https://github.com/ksvc/KSYMediaPlayer_Android](https://github.com/ksvc/KSYMediaPlayer_Android)

### 工程目录结构
SDK提供了直播库与点播库，其区别可查看如下链接[https://github.com/ksvc/KSYMediaPlayer_Android/wiki/LiveAndVod](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/LiveAndVod)   
**直播库与点播库下的jar包并无区别**

* KsyunPlayerDemo: 播放SDK的demo工程
* doc: 接口文档
* libs_live: 直播库
   * libs_live/[armeabi/armeabi-v7a/arm64-v8a/x86/x86_64]: 各平台的动态库
   * libs_live/libksyplayer.jar: 播放SDK的jar包
   * libs_live/libksystat.jar: 金山云统计模块
* libs_vod: 点播库
   * libs_vod/[armeabi/armeabi-v7a/arm64-v8a/x86/x86_64]: 各平台的动态库
   * libs_vod/libksyplayer.jar: 播放SDK的jar包
   * libs_vod/libksystat.jar: 金山云统计模块

### 配置工程
此节内容适合使用`Android Studio`作为开发环境的用户。
在引入SDK的资源后，须在工程的`build.gradle`中添加如下内容：
```
//新版本直播库已支持jcenter
//dependencies {
//    compile files('src/main/libs/libksyplayer.jar')
//    compile files('src/main/libs/libksystat.jar')
//}
//引用jcenter
dependencies {
    ...
    compile 'com.ksyun.media:libksyplayer-java:1.9.2'
    compile 'com.ksyun.media:libksyplayer-armv7a:1.9.2'
    compile 'com.ksyun.media:libksyplayer-arm64:1.9.2'
    ...
}


```
[新版本直播库已支持jcenter](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/KSYPlayerJCenter)
### 混淆
请不要混淆SDK提供的jar包，在混淆配置中可添加如下语句
```
-keep class com.ksyun.media.player.**{ *; }
-keep class com.ksy.statlibrary.**{ *;}
```
### 系统权限
在您开始开发前，需要在您AndroidManifest.xml里添加如下权限，如若没有添加相应的权限，则会出现播放错误
```java
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.READ_PHONE_STATE" />