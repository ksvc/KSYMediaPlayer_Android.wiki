# 播放SDK FAQ

**1. 硬解前后台切换黑屏/花屏**  
[解决方法使用:KSYTextureView](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/KSYTextureView)    

**2. x86版本SDK在android6.0上崩溃**

 解决方法: 使用现有的x86版本SDK，上层应用开发时选用的SDK版本应小于23;

**3. 播放暂停旋转屏幕画面显示异常**   
 此问题主要出现在使用SurfaceView软解场景下，解决方法是在surfaceChanged中调用setVideoScalingMode使画面更新;
