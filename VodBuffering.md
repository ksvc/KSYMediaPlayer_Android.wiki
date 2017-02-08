##缓存策略
对于点播播放的缓存策略不同版本略有不同，具体如下所示：

####Android SDK 1.7.1及以下版本   
点播播放不支持```setBufferTimeMax```设置，只支持```setBufferSize```设置。默认缓冲大小为15M    

####Android SDK 1.7.2及以上版本   
* 点播播放支持```setBufferTimeMax```设置，按照时间来进行缓冲    
* 点播播放支持```setBufferSize```设置，按照数据大小进行缓冲    
* 不支持同时设置以最后设置为准，请注意调用顺序。
    
#####注意事项
* 当```setBufferSize```最后调用生效后会将默认的buffer time最大值调整为3600秒，当缓冲数据达到设置的buffer size或者3600秒缓冲停止    
* 当```setBufferTimeMax```最后调用生效后会将默认的buffer size最大值调整为100M ，当缓冲数据达到设置的buffer time或者100M缓冲停止   
* 若用户没有调用```setBufferSize```和```setBufferTimeMax```则点播播放按数据大小方式缓冲数据，默认值为15M达到此阈值停止缓冲


