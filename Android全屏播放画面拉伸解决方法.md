播放器类KSYMediaPlayer提供接口 **setVideoScalingMode**，可以设置视频伸缩模式
```
KSYMediaPlayer player = KSYMediaPlayer.Builder(mContext).build();

// 填充模式
player.setVideoScalingMode(KSYMediaPlayer.VIDEO_SCALING_MODE_SCALE_TO_FIT);
// 裁剪模式
player.setVideoScalingMode(KSYMediaPlayer.VIDEO_SCALING_MODE_SCALE_TO_FIT_WITH_CROPPING);
```