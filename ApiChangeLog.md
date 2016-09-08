## Android播放SDK接口变动记录
本文档主要记录Android播放SDK不同版本的接口变动情况

### v1.5.1
* Release Note: [https://github.com/ksvc/KSYMediaPlayer_Android/releases/tag/v1.5.1](https://github.com/ksvc/KSYMediaPlayer_Android/releases/tag/v1.5.1)

##### 相关Wiki
[setDecodeMode](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/hardwareDecode)   
[reload](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/reload)
##### 新增接口
```java
public void setDecodeMode(KSYDecodeMode mode)
public void setVideoRenderingState(int state)
```
##### 删除接口
```java
public void setCodecFlag(int flag)
```
##### 接口变动
```java
public void reload(String url, KSYReloadMode mode)
改为
public void reload(String url, boolean flushBuffer, KSYReloadMode mode)
```