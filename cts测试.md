#cts测试

本测试说明ubuntu中进行测试，在windows相关需要自己进行一定修改

测试前需要准备：

1.下载安装android-sdk：

下载地址：http://developer.android.com/sdk/index.html

安装参照官网教程

设置环境变量：

    $vi ~/.bashrc    
    添加   
    PATH=/home/chyz/android-related/android-sdk/Android/platform-tools:$PATH    
   

2.下载cts测试包：

下载地址： https://dl.google.com/dl/android/cts/android-cts-5.1_r4-linux_x86-x86.zip

下载版本：5.1-r4

3.利用wifi调试android-x86(adb连接)

（1）启动adbd服务

打开终端运行shell命令:

    su
    setprop service.adb.tcp.port 5555
    stop adbd
    start adbd
    
 上面su命令表示切换到root状态，setprop service.adb.tcp.port 5555表示设置adb tcp连接的端口为5555。stop adbd start adbd表示重启adbd服务。

这时到手机的设置->系统->网络里查看手机ip地址多少，如为192.168.1.193

（2）在测试机上进行adb连接（默认ubuntu中）

输入：

    adb connect 192.168.1.193 （android-x86的ip,注意需要连在同一局域网中）

表示adb连接到手机，连接成功会显示connected to 192.168.1.194:5555或already connected to 192.168.1.194:5555。如果adb命令没有找到，添加android sdk的tools目录到系统path中。

（3）测试连接是否成功

输入：

    adb shell
    
看是否进入android-x86中的shell,正常进入后可以exit

(4)android-x86相关安设置

    可以参照官方测试前设置，网址如下：
    
    以下是我摘取较为重要的，参照可以完成cts测试


6.Do a factory data reset on the device (Settings > storage > Factory data reset).

Warning: This will erase all user data from the device.

7.Make sure no lock pattern is set on the device (Settings > Security > Screen Lock

should be 'None').

8.Make sure the "USB Debugging" development option is checked (Settings >

Developer options > USB debugging).

9.Settings > Developer options > Stay Awake is checked

10.Settings > Developer options > Allow mock locations is checked

11.device is connected to a functioning Wi-Fi network (Settings > Wi-Fi)

12.device is at the home screen at the start of CTS (Press the home

button).

13.While a device is running tests, it must not be used for any other tasks.

14.Do not press any keys on the device while CTS is running. Pressing keys or

touching the screen of a test device will interfere with the running tests and may

lead to test failures.

16.Set up device administration tests:

(1).adb install android-cts/repository/testcases/CtsDeviceAdmin.apk

(2).On the device, enable Settings > Security > Device Administrators >

android.deviceadmin.cts.CtsDeviceAdmin* settings 


##进行测试：

    cd where/your/android-cts/tools
    ./cts-tradefed
    cts-tf > help  (可以了解相关的help内容)
    run cts --plan CTS （进行CTS测试）
    
完整测试时间较长，大概需要3小时
