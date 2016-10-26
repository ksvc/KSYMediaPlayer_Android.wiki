## 播放视频坐标平移
### 接口定义
```java
/**
 * 设置视频的水平和垂直方向的平移量。以手机屏幕中心为原点建立坐标轴,横纵轴坐标各自平行于手机屏幕边缘。
 * 归一化处理后,手机屏幕的坐标取值范围为[-1.0, 1.0]
 * 仅在{@link #VIDEO_SCALING_MODE_SCALE_TO_FIT}模式下本接口方可生效
 * 
 * @param horizontal 水平方向的平移量,范围为 -1.0至1.0,大于0表示水平向右移动,反之则水平向左移动
 * @param vertical 垂直方向的平移量,范围为 -1.0至1.0,大于0表示垂直向上移动,反之则垂直向下移动
 */
public void setVideoOffset(float horizontal, float vertical)
```
![offset](images/player_video_offset_coordinate_sample.png)
### 注意事项
版本要求: v1.6.2及以上   
软解: 可使用KSYMediaPlayer和[KSYTextureView](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/KSYTextureView)   
硬解: 建议使用[KSYTextureView](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/KSYTextureView)

### 使用示例
以下示例表示视频向上平移距离为屏幕高的30%
```java
// 使用KSYMediaPlayer
KSYMediaPlayer ksyMediaPlayer;
ksyMediaPlayer.setVideoOffset(0.0f, 0.3f);

// 使用KSYTextureView
KSYTextureView mVideoView;
mVideoView.setVideoOffset(0.0f, 0.3f);
```