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

# 三、HTTP请求与响应报文
## HTTP请求报文
GET /index.html HTTP/1.1->请求行 请求方法、资源路径、HTTP版本
Host: www.example.com
User-Agent: Mozilla/5.0
Accept: text/html
Connection: keep-alive
首部行 Host、User-Agent等
空行 标志首部结束
实体主体 可选，例如POST提交的数据

## 常用请求方法
方法 功能
GET 获取资源
POST 向服务器提交数据
HEAD 获取响应首部，不获取响应主体
PUT 创建或替换指定资源
DELETE 请求删除指定资源
OPTIONS 查询支持的通信选项
考试重点通常是GET、POST和HEAD。

## HTTP响应报文
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1250
Connection: keep-alive

<html>
  ...
</html>
组成部分 内容
状态行      HTTP版本、状态码、原因短语
首部行        内容类型、长度、缓存信息等
空行         标志首部结束
实体主体      返回的资源数据

## 常见HTTP状态码
![[Pasted image 20261230202626.png]]
1xx：信息提示
2xx：请求成功
3xx：重定向及缓存相关
4xx：客户端错误
5xx：服务器错误

## 四、HTTP非连续连接与持续连接
这是HTTP计算题的核心
设客户端与服务器之间的RTT为R
假设一个网页包含1个HTML基本文件和3张图片->四个web对象
## 非持续连接
Non-persistent HTTP：每个Web对象使用一个独立的TCP连接。
![[Pasted image 20261230202913.png]]
TCP连接建立 = 1 RTT

HTTP请求与响应 = 1 RTT

每个对象总时延 = 2 RTT
总时延 = 2 × 4 RTT  = 8 RTT

## 持续连接

