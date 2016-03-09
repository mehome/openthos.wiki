Talk with chaozhuo
===
谢仲天的理解：

* 建立应用白名单---应用支持窗口化起动的话，将会对其进行window frame的包含；也就是说 decor view 上包了自己设计的window-frame
* 会有一个Token 标记应用程序打开的记录，下一次打开时判断其所处的状态（包含位置、大小）
* 新创建一个自己的Decor-container 挂原生安卓的content（也就是app的整个内容），这样基于decor-container来实现对窗口大小的调整；
* 限制应用的最小窗口大小；

罗浩的理解：

* 第一，明确了所以为的开始菜单是在systemUI中实现，这和我们之前想的不同，及时纠正了方向的错误。并将了解systemUI作为下一步的目标。

* 第二，对launcher的修改都很基础，launcher可以当做普通的apk来对待。并且更欢launcher一样可以显示。

* 第三，view的实现方式是在顶层增加自己的view这一思路，之前没有想到。我认为这三点都是很好的思路和方法，值的继续研究和考察。