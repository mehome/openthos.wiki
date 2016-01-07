##20160107工作日志
**今日工作**

1. rc8-user版本功能测试，抓紧各个APP-log信息，并分别上传至各目录.地址：https://github.com/openthos/app-testing-results/
   各目录下有单个APP的测试结果，详见每个目录下的test-record.txt文件
2. rc8-user版本各APP测试结果汇总详见： https://github.com/openthos/app-testing-results/blob/master/app-lists.md
3. 此版本去除了手机应用 phone,message,contacts三个APP

**明日计划**

1.
2.

**今日文档**

1、撰写 [[system.img定制方法 | https://github.com/openthos/two-os-analysis ] 这是...
2、阅读 [[android-x86-5.1-cts测试 | https://github.com/openthos/openthos/wiki/cts%E6%B5%8B%E8%AF%95 ] 这是...
3、推荐 [[文档名称 | http://链接]] 介绍了...
4、收集 [[文档名称 | http://链接]] 文章解决了...
5、想看 [[文档名称 | http://链接]] 自己不理解，想学习...


##20160106工作日志
1. 收集rc8-eng版CTS测试结果，上传至：https://github.com/openthos/testing-analysis/tree/master/CTS-testresult
2. 进行rc8-eng功能测试，抓紧各个APP-log信息，并分别上传至各目录.地址：https://github.com/openthos/app-testing-results/
   各目录下有单个APP的测试结果，详见每个目录下的test-record.txt文件
3. rc8-eng各APP测试结果汇总详见： https://github.com/openthos/app-testing-results/blob/master/app-lists.md
4. 安装修改后的百度云apk包，安装后可以使用。可以将此包集成到发布版本中。如自己用下载的包安装仍无法使用。


##20160105工作日志
1. 收集CTS测试结果，与11.20号的那次对比查看了下。20160104 PASS数少。两次CTS测试均有大量的包未跑通。原因需细查
   测试结果已上传至：https://github.com/openthos/testing-analysis/tree/master/CTS-testresult
2. 学习refind下修改GRUB信息
3. rc7_eng版本上，执行enable_nativebridge后，回归验证issue所提交的BUG，并处理。
4. 提交三个版本存在的同性问题到issue上。
5. 下班前刚安装好RC8-eng版测试，周三进行功能测试，今晚先跑上CTS


##20160104工作日志
1. 查看CTS测试未保存LOG的原因，使用了普通用户，故LOG目录未生成。
2. 直连笔记本与测试机，在RC7 ENG版本上重新测试 CTS
3. 回单位开会，交接之前项目内容。
