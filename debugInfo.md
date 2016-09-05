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
 * @return 返回服务器地址，在收到 准备完成 onPrepared回调后有效
 */
public String getServerAddress()
```

### 网络相关信息
在播放HTTP视频时，SDK提供**DNS解析耗时**、**链接建立耗时**和**首个数据包耗时**三个数据   
获取方式如下所示   
##### DNS解析耗时
```java
Bundle bundle = ksyMediaPlayer.getMediaMeta();
KSYMediaMeta meta = KSYMediaMeta.parse(bundle);
if (meta != null)
    // 获取DNS解析耗时
    Log.d(TAG, "Http DNS Analyze Time Cost:" + meta.getAnalyzeDnsTime());    
```
##### 链接建立耗时
```java
if (meta != null)
    // 获取Http建连耗时
    Log.d(TAG, "Http Connect Time Cost:" + meta.getConnectTime());  
```
##### 首个数据包时间
```java
if (meta != null)
    // 获取Http首个数据包的耗时
    Log.d(TAG, "Http First Data Packet Time Cost:" + meta.getFirstDataTime());  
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

### 首个视频/音频帧的出现时间
需设置IMediaPlayer.OnInfoListener监听器，并监听回调事件
```java
public IMediaPlayer.OnInfoListener mOnInfoListener = new IMediaPlayer.OnInfoListener() {
    @Override
    public boolean onInfo(IMediaPlayer iMediaPlayer, int info, int extra) {
        switch(info) {
            case IMediaPlayer.MEDIA_INFO_AUDIO_RENDERING_START:
                Log.d(TAG, "First Audio!");
                break;
            case IMediaPlayer.MEDIA_INFO_VIDEO_RENDERING_START:
                Log.d(TAG, "First Video!");
                break;
            }

            return false;
    }
};
```

### 当前播放进度
```java
/**
 * @return 当前播放进度，单位：Ms
 */
public long getCurrentPosition()
```

### 播放时长
```java
/**
 * @return 视频总时长，单位：Ms
 */
public long getDuration()
```

### 获取可播放时长
播放点播视频时，本功能可用，且需设置IMediaPlayer.OnBufferingUpdateListener
```java
private SeekBar mPlayerSeekbar;

mPlayerSeekbar.setMax((int)ksyMediaPlayer.getDuration());
mPlayerSeekbar.setProgress((int)ksyMediaPlayer.getCurrentPosition());
private IMediaPlayer.OnBufferingUpdateListener mOnBufferingUpdateListener = new IMediaPlayer.OnBufferingUpdateListener() {
    @Override
    public void onBufferingUpdate(IMediaPlayer mp, int percent) {
        long duration = ksyMediaPlayer.getDuration();
        long progress = duration * percent/100;
        mPlayerSeekbar.setSecondaryProgress((int)progress);
    }
};
```
### 卡顿次数
```java
/**
 * @return 卡顿次数
 */
public int bufferEmptyCount()
```

### 卡顿总时长
```java
/**
 * @return 卡顿总时长，单位：Second
 */
public float bufferEmptyDuration()
```

### 最大缓冲时长
```java
/**
 * @return 最大缓存时长，该值为直播场景下触发追赶的阈值，单位：Second
 */
public float getBufferTimeMax()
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
```java
// 视频开播时间点
long mVideoStartTime = System.currentTimeMillis();

// 播放中，时间点1
long mVideoTime1 = System.currentTimeMillis();
long mVideoDownloadSize1 = getDownloadDataSize();

// 播放中，当前时间，大于时间点1
long mVideoTime2 = System.currentTimeMillis();
long mVideoDownloadSize2 = getDownloadDataSize();

// 平均码率
long averageBitrate = mVideoDownloadSize2 / (mVideoTime2 - mVideoStartTime);

// 瞬时码率
long realBitrate = (mVideoDownloadSize2 - mVideoDownloadSize1) / (mVideoTime2 - mVideoTime1);
```