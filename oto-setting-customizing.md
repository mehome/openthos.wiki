# 原Settings与OtoSettings设计对比，冗余功能总结

X: 可删除    
Y: 可保留    
N: 不确定，需确认   
Z: 扩展/更新

按照原settings模块分析

整体问题：
N:1，Settings及内部条目进入后，右上脚都存在search（搜索功能），此功能是否去掉?

Y: 保留

## 一 wireless&networks

### A，Wifi
#### 相同点：打开button，可检索无线，点击某项可弹出链接对话框
#### 不同点：

原settings中Wifi进入右上角，除search功能外还存在popupWindow选项（此选项包含三个功能--->Add network/Refresh/Advanced）
Add netWork  弹出对话框添加新的网络
Refresh    刷新当前无线网络
Advanced 功能较多--->
（1，network Notification 2，scanning always available 3 ，  
     keepWiFi on during sleep 4,install certificates 5,wiFi Direct   
     6,Wps push Button  7,wps pin Entry） 
以上功能是否全部去掉（或部分保留）

B，Bluetooth
相同点：打开button，可检索蓝牙，点击某项可弹出链接对话框
不同点：
Otosettings存在已链接设备项，以及可用设备项的区分
Settings右上角存在poupp的功能扩展（refresh/  rename this device /  show received files）
Refresh 刷新设备检测
Rename this device 重命名设备
Show receive files  展示历史记录

以上功能是否全部去掉（或保留部分）

C，More 
1，飞行模式（AirPlane mode）对应  隔离模式
2，Default Sms app 功能（删除）
3，Vpn功能
与otosettings出入较大（oto仅实现添加vpn以及我的vpn功能【输入用户名密码可链接】）
原settings包括密码设置包扩多项（None/Swipe/pattern/PIN/Password）
哪些功能无用可删除，需要确认

4，cellular networks（细胞网络）
包括四个功能显示：
是否开启漫游（data roaming）
数据类型3G/4G（preferred network type）
接入站点（access Point names）
网络代理（network operators）

以上功能可删除

5，mobile plan  功能  可删除

二，Device
A，jabol -->Disable Tieto Multiwindow  功能 可删除

B，Display
1，亮度调剂（Brightness level） 功能保留 差异不大
2，wallpaper设置
OtoSettings可自选壁纸（四选一），也可进入filemanger自己选择
Settings包含三种方式（gallery /live wallPapers/wallpapers）
其中有部分不可用，其中gallery可用，live wallpapers 不可用，wallpapers可调起其他应用选择，可用与否不确定。
功能删减确认。
3，Sleep
功能保留  
但OtoSettings包含是否接通电源两种状态情形（需功能扩展）
4，DayDream 
功能不明确，是否删除
5，FontSize
功能保留
6，when device is rotated
当屏幕旋转时，内容是否跟着旋转选择功能
删除与否，请确认
7，cast screen 
不知道是否与映射功能相匹配
保留与否请确认

C，Sound & notification
OtoSettings里没有音量设置相关功能
1，Media volume 调节
是否保留
2，Alarm volume 调节
功能是否保留
3，Ring volume 调节
功能是否保留
4，also vibrate for calls 功能
删除
5，Interruptions功能集合
包括（when calls and notification arrive/Priority interruptions
[Events and reminders/calls/message]/DownTime[Days]）
是否删除
6，phone ringtone  手机铃声
删除
7，Default notification ringtone  默认通知铃声
删除
8，when device is locked 
是否展示通知内容
功能不明确，是否删除
9，App notifcations
设置app的通知管理功能   
类似与otosettings中的通知管理，功能保留
10，notification access
通知监听 功能不明确，是否保留

D，Sorage
Internal storage
1，OtoSettings 要求内存/容量/cpu使用已饼状图显示
2，Settings容量已柱状图显示，功能是否保留
3，Total/availabel space 检测显示   是否保留
4，App（app data & mediacontent）内部包含全部应用以及正在运行的应用，功能保留，同otoSettings中的程序管理类似
右上角popup包含排序功能和重置app preference，此功能是否保留
5，cached data 内存显示与管理
删除

Sdcard
1，Mount Sd card
2，Erase Sd card    删除

Usb storage
1，Mount sd card
2，Erase sd casrd  功能不明确，删除确认

E，APPS
功能保留

F，APPs compatibility
Enable native bridge------>to support apps with native libraries

功能不明确，删除与否确认

G，User
Users & profiles 
此功能感觉不需要，删除确认


三，Personal
A，Location
是否开启定位功能，几种获取定位的方式，并显示位置

删除

B，Security
1，Scrren lock
几种锁屏方式选择【None/Swipe/pattern/pin/password】
otoSettings未涉及此功能，是否删除，还是保留部分，请确认

2，owner info
在锁屏界面上显示自定义信息
删除与否确认

3，encrypt table 加密
删除

4，make password visible 使密码可见
删除

5，Device administratos
设备管理者，是否激活开启
删除

6，storage type  存储类型
删除

7，trusted credentials
展示信任的证书（system/user）

删除

8，install from sd card
安装证书从sdcard中
删除

C，Account 
增加邮箱账户，并可以同步数据

功能确认，是否删除，OtoSettigns未涉及此功能

D，Language & input
1，Language（语言选择）
功能保留
2，spell checker
Otosettings 未涉及此功能
删除
3，current keyboard
当前键盘选择/输入法
输入法，功能保留

4，physical keyboard
物理键盘
Otosettings 未涉及
删除

5，Text-to-speech output
朗读文本功能
删除
6，mouse/trackpad

鼠标灵敏度，功能保留

E，backup&reset
备份与重置，功能保留


四，system
A，Date&Time
1，automatic date&time
功能保留
2，automatic timezone
功能保留
3，setDate
   setTime
 功能保留
4，select time zone
选择时区 功能保留
5，使用12还是24小时进制功能，otosettings没有涉及，功能保留确认

B，Accessibility
1，service 显示安装的服务
删除
2，captions  为图片配文字，并设置字体样式
删除
3，Magnification gestures
手势管理，触屏相关
功能确认，删除与否请确认

4，Large Test
删除
5，High contrast text
删除
6，power button ends call
明确功能，确认删除与否
7，auto-rotate screen
是否允许屏幕旋转
功能确认，是否删除确认
8，speak password
删除
9，Accessibility shortcut
功能确认（应该时截屏功能）
Otosettings未涉及此功能
删除
10，Text-to-speech output
删除
11，touch &hold delay
删除
12，color inversion
整个应用颜色反转，意义不大
删除
13，color correction
颜色矫正
删除

C，Printing
打印接口 保留

D，superUser

明确功能，确认是否需要保留

E，Developer options
开发者选项
内容特别多，otosettings未涉及此项，需要具体分析，看是否有必要保留部分还是全部删除

F，About Table
1，status
功能包括展示电池信息，SIm卡信息，Ip地址，WifiMac地址
但诸多信息原settings也未正确实现，需分析看是否有必要保留
2，legal information
Open source licenses（功能不明确）
Wallpaper信息展示
确认功能，删除确认
3，Manufacturer
   Mode number
  Android version
  Android security patch level
  BaseBand Version
  Kernel Version Gl driver version
 Build number
以上信息，部分与otoSettings的系统设置中的关于本机相匹，部分删除确认


