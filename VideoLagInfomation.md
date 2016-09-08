## 卡顿信息相关
本文档是介绍可从播放SDK获取的关于**卡顿**的相关信息

### 卡顿次数
```java
/**
 * @return 卡顿次数
 */
public int bufferEmptyCount()
```

### 卡顿总时长
```java
/**
 * @return 卡顿总时长，单位：Second
 */
public float bufferEmptyDuration()
```
### 实时解码帧率
```java
/**
 * @return 实时解码帧率
 */
public float getVideoDecodeFramesPerSecond() 
```

### 实时渲染帧率
```java
/**
 * @return 实时渲染帧率
 */
public float getVideoOutputFramesPerSecond() 
```