### 接口定义
```java
Android SDK v1.4.0及以前版本
/**
 * @param timeSecond 读取数据超时阈值，单位为秒，默认值为30s
 */
public void setTimeout(int timeSecond)
```

```java
Android SDK v1.4.1及以后版本
/**
 * @param prepareTimeout prepareAsync的超时阈值，单位为秒，默认值为10s
 * @param readTimeout 读取数据超时阈值，单位为秒，默认值30s
 */
public void setTimeout(int prepareTimeout, int readTimeout)
```

### 使用场景
在`网络播放`时，调用该接口有效。

### 使用示例
须在`prepareAsync`之前调用本接口
```java
KSYMediaPlayer ksyMediaPlayer;

// SDK版本为v1.4.0及以前
ksyMediaPlayer.setTimeout(30);
// SDK版本为v1.4.1及以后
ksyMediaPlayer.setTimeout(5, 20);

ksyMediaPlayer.prepareAsync();
```