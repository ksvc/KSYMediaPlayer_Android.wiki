### TextureView解决硬解花屏问题

### 问题
前后台切换时SurfaceView的Surface会被销毁和重新创建，因此必须销毁和重新创建硬件解码器，这样有可能出现花屏或黑屏的问题。

### 解决方案
使用TextureView代替surfaceView。
在使用时需要注意一下几点：   
1.Android 4.0(API Level 14)及以上版本；   
2.AndroidManifest.xml中需将android:hardwareAccelerated设置为true；

### TextureView使用
备份SurfaceTexture，以备从后台切回时使用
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
    //返回false表示需要手动释放SurfaceTexture，见onDestroy()
    //返回true表示onSurfaceTextureDestroyed后系统会自动回收SurfaceTexture，但是要保证播放已经结束不需要再使用SurfaceTexture。
    return  false;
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
释放备份的surfaceTexture
```java
protected void onDestroy(){
    super.onDestroy();
    //onSurfaceTextureDestroyed return false需要手动释放surfaceTexture
    if(mSurfaceTexture != null){
        mSurfaceTexture.release();
    }
    mVideoTextureView = null;
    mSurfaceTexture = null;
}
```
因为设置给播放器是用SurfaceTexture创建的surface，所以在切换前后台过程中SurfaceTexture是一直存在的，故不需要销毁和重新创建解码器。   
   
详细代码请见demo的PlayerUseTextureView.java
   