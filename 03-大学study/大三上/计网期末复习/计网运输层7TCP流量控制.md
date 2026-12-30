# 一、TCP流量控制的基本思想
## 为什么需要流量控制
发送方持续发送，占用接收方缓冲区
TCP 的解决方法是让接收方主动告诉发送方：
我当前还有多少缓冲空间，你最多还能发送多少数据。
这就是流量控制（Flow Control）。

## 流量控制和拥塞控制的区别
![[Pasted image 20261230171357.png]]
# 二、TCP接收缓冲区和rwnd
rwnd = 接收缓冲区总容量 - 已占用缓冲区容量
TCP 收到新数据，缓冲区占用增加，rwnd **减小**。

应用程序读取数据，缓冲区占用减少，rwnd **增大**。

缓冲区被填满时，rwnd 等于0。

## 接收缓冲区的计算变量
已占用空间 = *LastByteRcvd* - *LastByteRead*
![[Pasted image 20261230171643.png]]
rwnd = *RcvBuffer*
       - (LastByteRcvd - LastByteRead)
# 三、TCP首部中的窗口字段
Window(16位)
需要注意，TCP 首部中的窗口字段通告的是接收窗口，而不是拥塞窗口，也不是发送方当前剩余的可发送空间。

# 四、TCP发送窗口
## 发送窗口的四个区域
与之前GBN，SR活动窗口类似，但TCP按字节编号
![[Pasted image 20261230171915.png]]
变量 含义
SND.UNA 最早尚未确认的字节序号
SND.NXT 下一个新发送字节序号

- 已发送未确认字节数= SND.NXT - SND.UNA

- 发送窗口右边界= SND.UNA + rwnd

- 剩余可发送字节数= rwnd - 已发送未确认字节数
**发送窗口大小与剩余可发送数据量是两个不同的概念**
