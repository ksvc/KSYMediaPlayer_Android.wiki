###assert资源目录下的视频文件播放
支持版本:v1.6.4及以上版本

### 使用示例
```java
AssetFileDescriptor fd = null;
try {
    String assertVideo = "video.mp4"; //video.mp4为存储于assert目录下的视频文件
    fd =  getAssets().openFd(assertVideo);
    ksyMediaPlayer.setDataSource(fd.getFileDescriptor(), fd.getStartOffset(), fd.getLength());
} catch (Exception e) {
    e.printStackTrace();
}
```