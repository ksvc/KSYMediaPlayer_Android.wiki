### 自动开播
播放SDK提供``自动开播``的功能，即在调用接口``prepareAsync``之后会自动开始播放音视频   
该功能是默认**开启**

#### 关闭该功能
```java
/**
 * 必须在 prepareAsync 之前调用
 * 在prepare完成后是否自动开播,默认为 开启
 * @param state false时关闭自动开播功能，反之则开启自动开播功能
 */
public void shouldAutoPlay(boolean state)
```

#### 使用示例
```java
KSYTextureView mKsyTextureView;

mKsyTextureView.shouldAutoPlay(false); // 关闭自动开播功能

mKsyTextureView.prepareAsync();
```