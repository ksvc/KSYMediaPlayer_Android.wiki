## 音轨
播放器支持多音轨切换

#### 版本要求
播放SDK：v2.0.1及以上

### 相关接口
1. 获取音轨信息

打开带有音轨的文件时，可以获取到当前视频文件内的所有音轨信息
```java
/** 
 * 获取当前音轨信息
 * @return 返回KSYTrackInfo[]信息
**／
public KSYTrackInfo[] getTrackInfo()
```
2.切换音轨
```java
/**
 * 开启某(视频、音频、字幕)流
 * @param trackIndex 流索引
 */
public void selectTrack(int trackIndex)

/**
 * 关闭某(视频、音频、字幕)流
 * @param trackIndex 流索引
 */
public void deselectTrack(int trackIndex)
```

#### 示例代码
切换音轨之前，必须要先关掉原来的音轨，再打开指定的音轨
1. 获取所有音轨
```java
KSYTextureView mKsyTextureView;
// 获取当前流信息
KSYTrackInfo[] trackInfos = mKsyTextureView.getTrackInfo();

for (KSYTrackInfo info : trackInfos) {
    switch(info.getTrackType()) {//获取流类型（视频、音频、字幕）
        case ITrackInfo.MEDIA_TRACK_TYPE_AUDIO:
             Log.d("KSYMediaPlayer", "音轨");
             break;
    }
}
```

2.关闭音轨
```java
KSYTextureView mKsyTextureView;
ITrackInfo info;//关闭指定的info音轨
int audioIndex = info.getTrackIndex();//获取音轨索引
mKsyTextureView.deselectTrack(audioIndex);
```

3.打开音轨
```java
KSYTextureView mKsyTextureView;
ITrackInfo info;//打开指定的info音轨
int audioIndex = info.getTrackIndex();//获取音轨索引
mKsyTextureView.selectTrack(audioIndex);
```

