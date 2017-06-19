### 直播库支持jcenter仓库管理
   为方便版本管理与代码集成，``直播库``已发布到jcenter公共仓库
### 代码示例
   以使用播放SDK v1.9.2为例，在build.gradle文件添加如下代码
```java
dependencies {
    ...
    compile 'com.ksyun.media:libksyplayer-java:1.9.2'
    compile 'com.ksyun.media:libksyplayer-armv7a:1.9.2'
    compile 'com.ksyun.media:libksyplayer-arm64:1.9.2'
    ...
}
```

### 说明
libksyplayer-java提供了SDK的重要的类和接口，必须包含。SDK默认使用的是armv7a／arm64平台的库；
如果需要使用其他平台(armv5/x86/x86_64)的库，需要在build.gradle添加如下代码
```java
dependencies {
    ...
    compile 'com.ksyun.media:libksyplayer-java:1.9.2'
    compile 'com.ksyun.media:libksyplayer-armv5:1.9.2'
    compile 'com.ksyun.media:libksyplayer-x86:1.9.2'
    compile 'com.ksyun.media:libksyplayer-x86_64:1.9.2'
    ...
}
```