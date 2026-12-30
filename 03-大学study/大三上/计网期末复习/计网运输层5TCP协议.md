# 一、TCP协议的整体结构
![[Pasted image 20261230153244.png]]
# 二、TCP首部结构
![[Pasted image 20261230153404.png]]
![[Pasted image 20261230153425.png]]
## 数据偏移字段
与IPv4首部的IHL非常相似，都是以4字节为单位->表明TCP的首部长度
UDP首部长度固定8B

## 常见控制标志位
标志位 名称 作用
URG Urgent 紧急指针有效
ACK Acknowledgment 确认号字段有效
PSH Push 请求及时向应用层交付数据
RST Reset 复位连接
SYN Synchronize 同步序号，建立连接
FIN Finish 表示本方向数据发送结束
**ACK 标志位和确认号字段是两个不同的概念**。 ACK=1 表示确认号字段有效，而确认号的具体数值表示确认到了哪个字节位置。

# 三、MSS与MTU
## MSS 
最大报文段长度->指的是TCP，不包括TCP首部，也不包含IP首部
![[Pasted image 20261230153959.png]]

# MSS与TCP分段
![[Pasted image 20261230154049.png]]
# TCP序号
## TCP按字节编号
GBN，SR按分组编号
### 编号方式
第一个字节序号 = Seq
最后一个字节序号 = Seq + 数据长度 - 1
下一个新数据字节序号 = Seq + 数据长度

