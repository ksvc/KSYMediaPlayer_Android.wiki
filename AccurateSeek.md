###精准seek
针对播放短视频时进行seek操作经常会有无法seek到准确的位置的场景，故新增了接口:   
```void seekTo(long msec, boolean accurate)```

### 接口说明
```java
/**
 * 快进快退
 * @param msec 目标时间点,单位:毫秒
 * @param accurate 是否进行精准seek(目前只支持软解);accurate=false等同于public void seekTo(long msec);
 * @throws IllegalStateException
 */
 public void seekTo(long msec, boolean accurate);
```

###使用条件
支持版本: v1.6.5及以上版本   
解码支持: 软解    
播放建议: 建议小于3min的视频开启此功能，否则可能会影响seek速度
