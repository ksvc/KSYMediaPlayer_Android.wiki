### 接口定义
### 播放器静音

setPlayerMute(int mute)
设置播放器是否禁音
```java

if(ksyMediaPlayer!=null){
    if(mmute == false){
        ksyMediaPlayer.setPlayerMute(1);
        mmute = true;
    }else{
        ksyMediaPlayer.setPlayerMute(0);
        mmute = false;
    }
}
```