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
	SYN = 1
	ACK = 1
	Seq = y
	Ack = x + 1
- 这一个报文完成两项任务
	- 确认 A 的连接请求。
	- 向 A 通告 B 自己的初始序号。
- B 进入 SYN_RCVD 状态，等待 A 确认。
## 第三次握手：客户端确认服务器
- A收到SYN+ACK后，发送ACK报文
	SYN = 0
	ACK = 1
	Seq = x + 1
	Ack = y + 1

# 三、为什么必须进行三次握手
![[Pasted image 20261230163136.png]]
TCP 采用三次握手，是为了同步双方的初始序号，确认双向通信能力，并防止已经失效的连接请求导致错误地建立连接。
两次握手不能保证服务器收到客户端对其初始序号的确认，而四次握手没有必要，因为服务器可以将确认客户端 SYN 和发送自己的 SYN 合并为一个报文。

# 四、TCP四次挥手
## 为什么需要四次挥手
![[Pasted image 20261230163420.png]]
A发送FIN，仅代表A不发送新的应用数据，不意味着B完成
所以两个方向，需要分别关闭
## 四次挥手的完整过程
![[Screenshot_20261230_163817_com_openai_chatgpt_MainActivity.jpg]]

## 各个状态的含义
![[Pasted image 20261230164013.png]]
## 容易混淆的四个状态
![[Pasted image 20261230164105.png]]
# 四、TIME_WAIT 与2MSL
## 什么是MSL
MSL（Maximum Segment Lifetime）是 TCP 报文段在网络中允许存在的最大生存时间。
## 为什么不能发送完最后的ACK就立即关闭
原因一：保证最后一个 ACK 丢失后仍然能够重新确认。
如果丢失而A关闭，那么B会无法关闭
原因二：防止旧连接的报文干扰新连接。
网络中存在旧连接的报文，干扰新的TCP连接
注：进入TIME_WAIT的通常是主动关闭方

# 五、序号