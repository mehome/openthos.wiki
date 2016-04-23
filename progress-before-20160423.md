## openthos当前进展

  任务  | 人员 | 内容 | 时间点 | 备注 |4月23日进度
------------- | ------------- |-------------| ------------- | -------------| -------------
[Bootanimation](https://github.com/openthos/customized-android-analysis) | 定制组 | UI人员根据要求绘制开机动画相关的资源图片 |  |  | 已完成
[SetupWizard](https://github.com/openthos/customized-android-analysis) | 定制组 | 第一次启动的系统设置 |  |  | 已完成，
[startmenu](https://github.com/openthos/multiwin-analysis) | multiwin组 |开始菜单|   |  | 已完成
[任务栏](https://github.com/openthos/multiwin-analysis) | multiwin组 | 从左到右分别排列 开始按钮--导航栏的返回按钮<br>--Home按钮--任务栏主体--通知区域--状态栏入口按钮 |  | | 已完成
[状态栏以及<br>PanelHolder](https://github.com/openthos/multiwin-analysis) | multiwin组 | 通过状态栏按钮唤醒状态栏从系统右侧滑出，<br>状态栏显示内容；状态栏内容建议使用Android 5.1.1原生部分；<br>通知中心：显示时间、音量、wifi信号（设置模块功能） |  |  | 部分完成
[系统或者默认<br>集成应用<br>的资源文件](https://github.com/openthos/customized-android-analysis) | 定制组 | UI提供相关的资源之后，进行相关任务 |  |  | 已完成
[Topbar区域](https://github.com/openthos/multiwin-analysis) | multiwin组 |Topbar区域实现窗口的整体拖拽功能、从左到右为回退按钮、<br>topbar主体区域:最小化按钮、最大化按钮、关闭按钮 |  |  | 已完成
[回退按钮](https://github.com/openthos/multiwin-analysis) | multiwin组 |App进入子窗口之后的回退操作，以及回退到主窗口之后再次<br>点击退出应用程序的功能 | | | 已完成
[关闭按钮](https://github.com/openthos/multiwin-analysis) | multiwin组 |触发关闭应用程序 | | | 已完成
[最大化按钮](https://github.com/openthos/multiwin-analysis) | multiwin组 |触发应用程序窗口的最大化显示，显示区域为除去任务栏外<br>的其他屏幕可显示区域 | | | 已完成
[最小化按钮](https://github.com/openthos/multiwin-analysis) | multiwin组 |触发应用程序隐藏在任务栏（任务栏图标） | |  | 已完成
[拖拽缩放](https://github.com/openthos/multiwin-analysis) | multiwin组 | 鼠标按下拖动窗口右下角边框区域，实现应用程序窗口的缩放<br>（包括向上下左右及对角线八个方向的缩放） |  | | 已完成
[默认集成软件](https://github.com/openthos/customized-android-analysis) |定制组 |   |  | | 基本完成
[第三方软件](https://github.com/openthos/customized-android-analysis) | 定制组 | 安装，确保能够启动 |  |  | 基本完成 
[输入法？](https://github.com/openthos/app-testing-results/) | 测试组 | 支持中英文输入法 |  | | 已完成
[内核测试](https://github.com/openthos/kernelci-analysis/) | 测试组 | 四类机器的内核测试（2类笔记本，2类PC) | |  | 已完成
tieto | 定制组 | 1PC  1笔记本 | | | 已完成
[打印支持](https://github.com/openthos/printer-analysis) | printer组 | 完成打印DEMO，能够使HP P1108打印机在oto上打印 | | | 已完成demo，缺文档
[display支持](https://github.com/openthos/display-analysis) | display组 | 完成amd独显支持的测试，完成display setting的demo，能够oto上显示亮度，显示当前display系统信息 | | | 部分完成demo，缺文档
[自动测试](https://github.com/openthos/kernelci-analysis/)| 测试组 | 搭建基于qemu/kvm的自动测试框架，可自动编译 | | | 已完成，缺文档

## 下一阶段的主要任务：

1. 完善multiwin，目前还有大量bug和功能没有修复和完成
1. 开展部分系统应用的开发，完善oto的使用
1. 开展测试和自动测试
1. display和printer集成到oto中，可正常使用
1. 测试更多应用和硬件，发现现有oto的不足
1. 由于测试人员有限，后续将考虑开发人员等都要使用本系统进行开发测试