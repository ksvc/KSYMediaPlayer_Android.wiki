### 接口定义
```java
/**
 * @param mirror 设置是否开启视频镜像功能。ture:开启视频镜像，false:关闭镜像画面正常显示；
 */
public boolean setMirror(boolean mirror)
```

### 使用场景
可在prepared之前或者播放过程中调用此接口

### 生效版本
```
v1.6.1及以后版本
```

### 使用示例
```java
KSYMediaPlayer ksyMediaPlayer;

ksyMediaPlayer.setMirror(true); //画面镜像显示

ksyMediaPlayer.prepareAsync();
```