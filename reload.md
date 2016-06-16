### 接口定义
```java
/**
 * @param url 播放地址
 * @param flushBuffer 是否丢弃播放器中旧的数据
 */
public void reload(String url, boolean flushBuffer)
```

### 使用场景
建议在`直播`场景下使用   
1. 发起重连的行为   
2. 播放新的视频   
3. 收到onInfo消息：MEDIA_INFO_SUGGEST_RELOAD

### 使用示例
```java
KSYMediaPlayer ksyMediaPlayer;

// 假设最初播放地址为mVideoUrl1
String mVideoUrl1 = "http://test.rtmplive.com/live/test1.flv";
String mVideoUrl2 = "http://test.rtmplive.com/live/test2.flv";

// 重新链接
ksyMediaPlayer.reload(mVideoUrl1, false);

// 播放新的视频
ksyMediaPlayer.reload(mVideoUrl2, true);

// reload成功后会有消息回调
public IMediaPlayer.OnInfoListener mOnInfoListener = new IMediaPlayer.OnInfoListener() {
    @Override
    public boolean onInfo(IMediaPlayer iMediaPlayer, int info, int extra) {
        if(info == IMediaPlayer.MEDIA_INFO_RELOADED)
            Log.d(TAG, "Succeed to reload video.");
        return false;
    }
};
```