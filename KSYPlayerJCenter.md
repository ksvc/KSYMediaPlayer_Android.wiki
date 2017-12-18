### 直播库支持jcenter仓库管理
   为方便版本管理与代码集成，``直播库``已发布到jcenter公共仓库
### 支持版本
```
v2.1.2
v2.1.1
v2.1.0
v2.0.5
v2.0.4
```
### 代码示例
以使用播放SDK v2.1.2为例，在build.gradle文件添加如下代码
```java
dependencies {
    ...
    compile 'com.ksyun.media:libksyplayer-java:2.1.2'
    compile 'com.ksyun.media:libksyplayer-armv7a:2.1.2'
    compile 'com.ksyun.media:libksyplayer-arm64:2.1.2'
    ...
}
```

### 说明
libksyplayer-java提供了SDK的核心播放类、播放控件和接口，必须包含。   
SDK推荐只使用armv7a／arm64平台的库   
如果需要使用其他平台(armv5/x86/x86_64)的库，需要在build.gradle添加如下代码
```java
dependencies {
    ...
    compile 'com.ksyun.media:libksyplayer-armv5:2.1.2'
    compile 'com.ksyun.media:libksyplayer-x86:2.1.2'
    compile 'com.ksyun.media:libksyplayer-x86_64:2.1.2'
    ...
}
```