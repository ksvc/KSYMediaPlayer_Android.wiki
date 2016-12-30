##主动旋转
用户在播放过程中通过调用旋转设置接口以达到视频画面旋转的目的,处理如下：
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

##被动旋转
某些视频源带有旋转属性或者视频源中间的某段画面角度发生了变化，此需要播放器端在某些时候需要对应的进行处理    
具体详见[here](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/RotateVideoPlay)

