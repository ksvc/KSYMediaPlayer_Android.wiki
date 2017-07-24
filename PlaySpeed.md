### 倍速播放
播放SDK提供倍速播放的功能，相应接口及使用方法如下所示

#### 版本要求
在Android播放``v2.0.2``及以后版本支持播放过程中变速

#### 接口定义
```java
/**
 * 设置播放速度, 速度范围为 0.5~2.0
 *
 * @param speed 目标播放速度
 */
public void setSpeed(float speed)

/**
 * 获取当前播放速度,1.0f为正常播放速度
 *
 * @param speed 返回默认值
 * @return 当前播放速度
 */
public float getSpeed(float speed)
```
#### 使用示例
```java
KSYTextureView mKsyTextureView;

mKsyTextureView.setSpeed(1.5f);

mKsyTextureView.prepareAsync();
```