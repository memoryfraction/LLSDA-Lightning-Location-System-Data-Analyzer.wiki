以下为LLDSA在windows 平台下的使用说明， 目的：使用范例LLS数据生成日分布、月分布、年分布图。

0 确保您正在使用WINDOWS操作系统， 并拥有C#开发环境，本文以Visual Studio Community 2019版本为例。

1 前往以下地址，下载，安装.NET CORE
https://dotnet.microsoft.com/download

2 下载本项目源码。

3 双击打开 "LLSDA.sln", 按F5运行LLSDA.Client.Winform项目，将得到如下界面
![Winform](https://github.com/memoryfraction/LLSDA-Lightning-Location-System-Data-Analyzer/blob/master/Images/Client.Winform.Form.png?raw=true)


4 点击其中按钮，将绘制出年分布、月分布、时分布图并展示出来
![Sample Result Image](https://github.com/memoryfraction/LLSDA-Lightning-Location-System-Data-Analyzer/blob/master/Images/LightningTimeDistributionChart-%E9%9B%B7%E7%94%B5%E6%97%B6%E9%97%B4%E5%88%86%E5%B8%83%E5%9B%BE.png?raw=true)


5 如何使用其他的数据源而不是项目作者提供的范例数据？
打开IDE，LLDSA.Client.Winform项目Form1.CS。代码如下：
`/// <summary>
        /// 读取源文件，并获取数据到内存;
        /// </summary>
        private Task<List<BaseStrikeChina>> ReadDataAsync()
        {
            return Task<List<BaseStrikeChina>>.Run(() => {
                var strikes = new List<BaseStrikeChina>();
                var str = System.AppDomain.CurrentDomain.BaseDirectory;
                var srcFile1 = (new System.IO.DirectoryInfo(str)).Parent.Parent.Parent.Parent.Parent.FullName + @"\Documents\Sample Source Data\2008_07_09.txt";
                var srcFile2 = (new System.IO.DirectoryInfo(str)).Parent.Parent.Parent.Parent.Parent.FullName + @"\Documents\Sample Source Data\2008_07_09.txt";
                if (File.Exists(srcFile1))
                {
                    var fileProcessor = new LlsFileProcessor(srcFile1, Encoding.UTF8);
                    strikes.AddRange(fileProcessor.ReturnStrikesChinaByProcess());
                }

                if (File.Exists(srcFile2))
                {
                    var fileProcessor = new LlsFileProcessor(srcFile2, Encoding.UTF8);
                    strikes.AddRange(fileProcessor.ReturnStrikesChinaByProcess());
                }
                SrcFileLoadCompleted(this, new EventArgs());
                return strikes;
            });
        }`
修改srcFile1 ，srcFile2为目标LLS文件， 继续运行项目.  
注意事项： LLS文件需要编码为UTF-8格式，否则可能会导致读取乱码。