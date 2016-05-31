### 接口定义
```java
/**
 * @param timeSecond 读取数据超时阈值，单位为秒
 */
public void setTimeout(int timeSecond)
```

### 使用场景
在`网络播放`时，调用该接口有效。SDK默认值为30s

### 使用示例
须在`prepareAsync`之前调用本接口
```java
KSYMediaPlayer ksyMediaPlayer;

ksyMediaPlayer.setTimeout(30);

ksyMediaPlayer.prepareAsync();
```