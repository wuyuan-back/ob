# 一、HTTP解决什么问题
HTTP（Hypertext Transfer Protocol，超文本传输协议）是一种应用层协议，用于规定客户端与服务器之间请求和响应的格式及交互规则。
![[Pasted image 20261230201921.png]]
HTTP的主要特点：
采用客户端—服务器架构。
采用请求—响应模式。
HTTP本身是无状态协议。
HTTP/1.0、HTTP/1.1和HTTP/2使用TCP，HTTP/3使用QUIC。
HTTP默认端口80，HTTPS默认端口443。

# 二、网页与web对象
网页index.html也算一个web对象
如果题目说一个HTML文件包含10张图片，那么通常需要获取11个Web对象，而不是10个。
这是后面RTT计算的重要前提。

# 三、H