##2016年1月6日

1. 完成对源码的修改，使user版本的android-x86可以启动，修改内容在[[related-problems]]

2. 尝试对android-x86进行定制，目标是减少多余的内置app，现在已经可以裁剪掉电话，短信，联系人等，并且能够正常运行，具体最终版裁剪需要明天进行讨论得出

3. 尝试将phoenixos中的相关镜像替换android-x86中的镜像，保留kernel进行镜像的生成，未果

4. 对system的定制进行了学习


##2016年1月5日

1. 完成针对4.4-rc8内核生成user,userdebug以及eng的android-x86镜像，经过测试user版的无法正常启动，其他版本较为正常

2. 对安卓emulator相关进行学习与研究

3. 对phoenixos进行相关安装和使用测试

明天计划：

1. 完成对cts测试结果的相关分析与分类

2. 针对android-x86进行定制与裁剪

3. 继续android-x86变化进行分析