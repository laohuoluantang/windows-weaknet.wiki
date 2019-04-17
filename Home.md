Welcome to the windows-weaknet wiki!
1、软件 Network Emulator
2、USB转网口
3、win7（只能用win7）

安装Network Emulator，安装usb转网口设备所提供的驱动，
1、将usb转网口的网线连接到设备，将新的网口转usb设备的网络适配器设置为自动获取ip，将原有的本地连接共享打开
2、打开Network Emulator，新建一个new filter，选择电脑的网卡
若有问题无法获取ip，重复1 2
3、带宽限制，延时等与时间有关的模拟均不精确（包括用交换机限制带宽）




在win10上使用clumsy，不过模拟的丢包方式较少
在Filtering输入框中输入outbound 表示对计算机所有发送出去的数据包处理，若要限制可加上ip.DstAddr  and ip.DstAddr 
其他步骤同Network Emulator
inbound 表示对计算机所有的输入数据包限制

3、WANemv（丢包工具，基于linux的tc）

4、测试显示器延时，电脑屏幕复制模式（windows + P）接到测试屏幕，电脑运行时钟，摄像机对准电脑和屏幕拍照，观察时钟显示差值（视频延迟同理）

5、无用skill，需使用网络损伤仪

测试音频延迟可用示波器同时抓取发送端的声音和接收端的声音波形，查看波形水平时间差
