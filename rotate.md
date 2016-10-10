### 接口定义
设置**逆时针**旋转角度
```java
/**
 * @param degree 只能设置90/180/270中的某个值
 */
public boolean setRotateDegree(int degree)
```

### 使用场景
**软解**时可直接使用KSYMediaPlayer   
**硬解**建议使用播放控件[KSYTextureView](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/KSYTextureView)

### 使用示例
```java
KSYMediaPlayer ksyMediaPlayer;

ksyMediaPlayer.setRotateDegree(90);
```