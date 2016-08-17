### 接口定义
```java
/**
 * @param bufferTimeSecond 播放器在直播场景下缓冲的最大阈值，单位为秒
 */
public void setBufferTimeMax(float bufferTimeSecond)
```

### 使用场景
在播放`直播`视频时，可调用该接口，该阈值亦为直播`追赶`的阈值

### 注意
如果设置的值为0.0f时会关闭直播追赶功能，主播和观众之间的延迟会较大

### 使用示例
```java
KSYMediaPlayer ksyMediaPlayer;

ksyMediaPlayer.setBufferTimeMax(5.0f);

ksyMediaPlayer.prepareAsync();
```