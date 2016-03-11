1. 使用Java类VideoSurfaceView替代播放器原来使用的SurfaceView，需要修改相应的布局文件
2. 在onPrepared回调里添加如下代码
<pre>
if(mVideoSurfaceView != null)
{
        mVideoSurfaceView.setVideoDimension(ksyMediaPlayer.getVideoWidth(), ksyMediaPlayer.getVideoHeight());
        mVideoSurfaceView.requestLayout();
}
</pre>
3. 调用VideoPlayerActivity中的方法scaleVideoView不会全屏播放，会留有黑边。如果需求全屏播放且不拉伸画面，不能调用此方法。
4. git show 83d90d4可查看主要修改内容