为什么使用LLDSA?     
场景解释：小明正在忙毕业论文或科研课题，手上有闪电定位数据，需要一份闪电定位数据的分析图/文字描述（年、月、日分布）。 
简单的分析Excel可以通过宏编程应付，更为复杂的应用宏也有些无能为力。 这时，通过LLDSA，他可以简单的步骤修改数据源，实现分析结果。 如果希望深入，可以更多了解LLDSA的原理。

以下为LLDSA在windows 平台下的使用说明， 目的：使用范例LLS数据生成日分布、月分布、年分布图。

0 确保您正在使用WINDOWS操作系统， 并拥有C#开发环境，本文以[Visual Studio Community 2019](https://visualstudio.microsoft.com/downloads/?rr=https%3A%2F%2Fwww.google.com%2F)(免费版)版本为例。

1 前往以下地址，下载，安装.NET CORE
https://dotnet.microsoft.com/download

2 下载本项目源码
![下载方式截图](https://github.com/memoryfraction/LLSDA-Lightning-Location-System-Data-Analyzer/blob/master/Images/DownloadButton.png)

3 双击打开 "LLSDA.sln", 按F5运行LLSDA.Client.Winform项目，将得到如下界面
![Winform](https://github.com/memoryfraction/LLSDA-Lightning-Location-System-Data-Analyzer/blob/master/Images/Client.Winform.Form.png?raw=true)


4 点击其中按钮，将绘制出年分布、月分布、时分布图并展示出来
![Sample Result Image](https://github.com/memoryfraction/LLSDA-Lightning-Location-System-Data-Analyzer/blob/master/Images/LightningTimeDistributionChart-%E9%9B%B7%E7%94%B5%E6%97%B6%E9%97%B4%E5%88%86%E5%B8%83%E5%9B%BE.png?raw=true)


5 如何使用其他的数据源而不是项目作者提供的范例数据？
打开IDE，LLDSA.Client.Winform项目Form1.CS。代码如下：
![Source File Data Code Print Screen](https://github.com/memoryfraction/LLSDA-Lightning-Location-System-Data-Analyzer/blob/master/Images/SrcCode.png?raw=true)
修改65  66 行 srcFile1 ，srcFile2为目标LLS文件， 继续运行项目.  
注意事项： LLS文件需要编码为UTF-8格式，否则可能会导致读取乱码。

欢迎成为LLSDA的贡献者