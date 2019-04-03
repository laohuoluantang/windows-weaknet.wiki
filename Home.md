Welcome to the windows-weaknet wiki!
1、软件 Network Emulator
2、USB转网口
3、win7（只能用win7）

安装Network Emulator，安装usb转网口设备所提供的驱动，将usb转网口的网线连接到设备，将新的网口转usb设备的网络适配器设置为自动获取ip，将原有的本地连接共享打开
打开Network Emulator，新建一个new filter，选择电脑的网卡

在win10上使用clumsy，不过模拟的丢包方式较少
在Filtering输入框中输入outbound 表示对计算机所有发送出去的数据包处理，若要限制可加上ip.DstAddr  and ip.DstAddr 
其他步骤同Network Emulator
inbound 表示对计算机所有的输入数据包
