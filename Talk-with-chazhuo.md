Talk with chaozhuo
===
谢仲天的理解：

* 建立应用白名单---应用支持窗口化起动的话，将会对其进行window frame的包含；也就是说 decor view 上包了自己设计的window-frame
* 会有一个Token 标记应用程序打开的记录，下一次打开时判断其所处的状态（包含位置、大小）
* 新创建一个自己的Decor-container 挂原生安卓的content（也就是app的整个内容），这样基于decor-container来实现对窗口大小的调整；
* 限制应用的最小窗口大小；