### 获取版本
```java
/**
 * @return 返回SDK版本号
 */
public String getVersion()
```

### 获取服务器IP
```java
/**
 * @return 返回服务器地址
 */
public String getServerAddress()
```

### 网络相关信息
在播放HTTP视频时，SDK提供DNS解析耗时和链接建立耗时
```java
Bundle bundle = ksyMediaPlayer.getMediaMeta();
KSYMediaMeta meta = KSYMediaMeta.parse(bundle);
if (meta != null)
{
    // 获取Http建联耗时
    Log.d(TAG, "Http Connect Time Cost:" + meta.mHttpConnectTime);
    // 获取Http DNS解析耗时
    Log.d(TAG, "Http DNS Time Cost:" + meta.mAnalyzeDnsTime);         
}
```

### 视频宽高
```java
/**
 * @return 视频宽度
 */
public int getVideoWidth()

/**
 * @return 视频高度
 */
public int getVideoHeight()
```

### QOS信息
在播放过程中获取播放器缓存数据等信息
```java
/**
 * @return KSYQosInfo的对象
 */
public KSYQosInfo getStreamQosInfo();
```
类KSYQosInfo的定义如下
```java
public class KSYQosInfo {
    /**
     *  音频缓存数据量大小，单位：Byte
     */
    public int audioBufferByteLength;
    /**
     * 音频缓存数据时长，单位：Ms
     */
    public int audioBufferTimeLength;
    /**
     * 开播后音频总数据量，单位：Byte
     */
    public long audioTotalDataSize;

    /**
     * 视频缓存数据量大小，单位：Byte
     */
    public int videoBufferByteLength;
    /**
     * 视频缓存时长，单位：Ms
     */
    public int videoBufferTimeLength;
    /**
     * 开播后视频总数据量，单位：Byte
     */
    public long videoTotalDataSize;

    /**
     * 开播后音视频总数据量，单位：Byte
     */
    public long totalDataSize;
}
```

### 数据下载量
```java
/**
 * @return 开播后下载数据总量大小，单位：KB
 */
public long getDownloadDataSize()
```

### 码率计算