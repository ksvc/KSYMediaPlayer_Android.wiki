## 原因
当APP工程的**libs**或**jniLibs**目录下有arm64-v8a文件夹并且APP在arm64的机器运行时，系统默认会从arm64-v8a这个目录中出查找so库，因播放SDK暂时只提供了armv7a的so库，就导致crash
## 解决方法
1. armv7a的so库可在arm64的机器上运行，如果APP对arm64-v8a没有强烈需求，可将APP工程**libs**或**jniLibs**目录下的arm64-v8a文件夹删除
2. 本播放SDK将来会提供arm64-v8a的so库