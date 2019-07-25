以下为LLDSA在windows 平台下的使用说明， 目的：使用范例LLS数据生成日分布、月分布、年分布图。

0 确保您正在使用WINDOWS操作系统， 并拥有C#开发环境，本文以Visual Studio Community 2019版本为例。

1 前往以下地址，下载，安装.NET CORE
https://dotnet.microsoft.com/download

2 下载本项目源码。

3 双击打开 "LLSDA.sln", 按F5运行LLSDA.Client.Winform项目，将得到如下界面
![Winform](https://github.com/memoryfraction/LLSDA-Lightning-Location-System-Data-Analyzer/blob/master/Images/Client.Winform.Form.png?raw=true)


4 点击其中按钮，将绘制出年分布、月分布、时分布图并展示出来
![Sample Result Image](https://github.com/memoryfraction/LLSDA-Lightning-Location-System-Data-Analyzer/blob/master/Images/LightningTimeDistributionChart-%E9%9B%B7%E7%94%B5%E6%97%B6%E9%97%B4%E5%88%86%E5%B8%83%E5%9B%BE.png?raw=true)