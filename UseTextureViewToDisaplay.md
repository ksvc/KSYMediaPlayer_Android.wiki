### TextureView解决硬解花屏问题

### 问题
前后台切换时SurfaceView的Surface会被销毁和重新创建，因此必须销毁和重新创建硬件解码器，这样有可能出现花屏或黑屏的问题。

### 解决方案
使用1.5.4(包括1.5.4)以上版本SDK建议使用KSYTextureView，具体用法见：
https://github.com/ksvc/KSYMediaPlayer_Android/wiki/KSYTextureView

1.5.4以下版本使用TextureView代替SurfaceView，用法见**[TextureView使用](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/UseTextureViewToDisaplay/_edit#textureview%E4%BD%BF%E7%94%A8)**
### 使用要求：  
1. 系统版本要求Android 4.1(API Level 16)及以上   
2. 需将AndroidManifest.xml中的`android:hardwareAccelerated`设置为true

### TextureView使用
备份SurfaceTexture，以备从后台切回时使用   
关于[onSurfaceTextureDestroyed返回值的含义](https://developer.android.com/reference/android/view/TextureView.SurfaceTextureListener.html#onSurfaceTextureDestroyed(android.graphics.SurfaceTexture))
```java
public void onSurfaceTextureAvailable(SurfaceTexture surface, int width, int height) {
    if(mSurfaceTexture == null) {
        mSurfaceTexture = surface;
    }
    else {
        //Can't do it here
        //mVideoTextureView.setSurfaceTexture(mSurfaceTexture);
    }
    if (mSurface == null){
        mSurface = new Surface(mSurfaceTexture);
    }
    if (ksyMediaPlayer != null){
        ksyMediaPlayer.setSurface(mSurface);
    }
};

public void onSurfaceTextureSizeChanged(SurfaceTexture surface, int width, int height) {
}
    
public boolean onSurfaceTextureDestroyed(SurfaceTexture surface) {
    //返回false, 需要在播放结束后调用mSurfaceTexture.release()手动释放
    //返回true, 系统会回收SurfaceTexture
    //mSurfaceTexture持有TextureView创建的SurfaceTexture，播放结束后将mSurfaceTexture设置为null，触发系统回收。
    return (mSurfaceTexture == null);
}

public void onSurfaceTextureUpdated(SurfaceTexture surface) {
}
```
从后台切回后，将备份的SurfaceTexture设置给TextureView
```java
protected void onResume() {
    super.onResume();
    reinitTextureView((TextureView) findViewById(R.id.player_surface));
    if(ksyMediaPlayer != null){
        ksyMediaPlayer.start();
        mPause = false;
    }
}

//android <=4.4 后台切回后不会再触发onSurfaceTextureAvailable，所以在此处调用setSurfaceTexture
public void reinitTextureView(TextureView view) {
    mVideoTextureView = view;
    mVideoTextureView.setSurfaceTextureListener(this);
    //需要检测Texture是否是available，否则在某些设备上会引起崩溃
    if (!mVideoTextureView.isAvailable()) {
        if (mSurfaceTexture != null) {
            mVideoTextureView.setSurfaceTexture(mSurfaceTexture);
        }
    }
}
```
释放SurfaceTexture
```java
private void videoPlayEnd() {

    ......
    mHandler = null;
    //播放退出调用videoPlayEnd，在此处将mSurfaceTexture设置为null,使onSurfaceTextureDestroyed返回true，系统自动回收mSurfaceTexture资源
    mSurfaceTexture = null;
    finish();
}
```
在前后台切换的过程中，SurfaceTexture并未被`系统`销毁，播放器用其作硬解码的视频渲染，故不需要销毁和重新创建硬件解码器   
详细代码请见demo的PlayerUseTextureView.java
   