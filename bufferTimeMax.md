### 接口定义
```java
/**
 * @param bufferTimeSecond 播放器在直播场景下缓冲的最大阈值，单位为秒
 */
public void setBufferTimeMax(float bufferTimeSecond)
```

### 使用场景
在播放`直播`视频时，可调用该接口，该阈值亦为直播`追赶`的阈值

### 注意事项
1. 设置的值为**0.0f**时会关闭直播追赶功能，主播和观众之间的延迟会较大
2. SDK对该接口可设置的最小值做出限制，如下所示:
```
v1.5.2及以前版本: 该接口可设置的最小值为 2.0(s)
v1.5.3及以后版本: 该接口可设置的最小值为 0.5(s)
```

### 使用示例
```java
KSYMediaPlayer ksyMediaPlayer;

ksyMediaPlayer.setBufferTimeMax(5.0f);

ksyMediaPlayer.prepareAsync();
```