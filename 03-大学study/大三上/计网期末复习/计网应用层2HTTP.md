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

## 持续连接（无流水线）
Persistent HTTP：多个Web对象共用同一个TCP连接。

![[Pasted image 20261230203114.png]]
总时延 = (N + 1) RTT N个对象
## 持续连接（有流水线）
HTTP流水线（Pipelining）允许客户端连续发送多个请求，而不必等待前一个请求的响应。
![[Pasted image 20261230203238.png]]
TCP连接建立 = 1 RTT
获取HTML = 1 RTT->先有html才知道要请求哪些照片
流水线获取3张图片 = 1 RTT
总时延 = 3 RTT
这里忽略了数据发送时延
## 三种方式对比
![[Pasted image 20261230203418.png]]
# 五、非持续HTTP的并行连接
除了流水线，浏览器还可以同时建立多个TCP连接，以提高资源获取效率。
HTML文件：1个
图片：10张
最大并行TCP连接数：4
![[Pasted image 20261230203543.png]]
N = HTML引用的其他对象数量
P = 最大并行连接数
批次数 = N / P 向上取整
总时延 = 2 RTT + 2 RTT × 批次数

## 六、HTTP无状态性与Cookie
## 什么是无状态协议
HTTP本身不要求服务器记住客户端之前的请求

## Cookie工作原理
![[Pasted image 20261230203755.png]]

![[Pasted image 20261230203808.png]]
cookie可以辅助，但是HTTP协议本身仍然是无状态
**全过程描述**：服务器通过响应报文中的Set-Cookie首部向客户端设置标识符，客户端保存该标识符，并在后续请求的Cookie首部中携带它。服务器可以根据标识符查询对应的用户状态，从而识别客户端。

# 七、Web缓存与代理服务器
Web缓存（Web Cache）将之前获取过的Web资源保存起来，从而减少重复访问源服务器。
Web缓存的主要优点是降低响应时延、减少网络流量、减轻源服务器负载。
## 条件GET
缓存中可能保存了旧版本的资源，因此需要判断服务器上的资源是否已经更新。
GET /index.html HTTP/1.1
Host: www.example.com
==If-Modified-Since==: Wed, 23 Dec 2026 10:00:00 GMT
HTTP：首部字段

未修改返回304，已修改返回200，并且返回更新后的资源

## DNS缓存与Web缓存的区别
![[Pasted image 20261230204146.png]]
# 八、HTTP综合计算
## 例1：DNS与不同HTTP连接方式
DNS解析时延 = 40 ms
Web服务器RTT = 30 ms
HTML基本文件 = 1个
HTML引用图片 = 6张
最大并行连接数 = 3

## 例2：Web缓存平均响应时延
和DNS缓存平均响应时延类似
![[Pasted image 20261230205153.png]]**流量计算与时延无关**
