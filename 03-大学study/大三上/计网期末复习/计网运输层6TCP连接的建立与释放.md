# TCP连接管理的基本思想
![[Pasted image 20261230162346.png]]
# 二、TCP三次握手
## 三次握手的完整过程
A->B连接
A 的初始序号 ISN = x
B 的初始序号 ISN = y
ISN为初始序号
![[Pasted image 20261230162529.png]]
## 第一次握手
- A->B SYN报文
	SYN = 1
	ACK = 0
	Seq = x
-  A进入 SYN_SENT 状态。
- 由于 SYN 消耗一个序号，因此 A 的下一个新发送序号为 x+1。
## 第二次握手：服务器确认并发起同步

- B 收到 SYN 后，发送 SYN+ACK 报文
	
- 
