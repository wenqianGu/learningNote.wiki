# Protocol
* TCP -> UDP
* IP
* HTTP
# URL /href -> uniform resource identifier ->统一资源标识符
* 目的：让我们能够访问到需要访问的资源
* Including protocal, auth,host,path,has
* protocl
    * https:// or mongodb 协议 
    * file 协议 smtp邮件传输协议 ftp协议
* auth
    * user: pass @ host
    * ip whitlisting 

* host 
    * hostname port
    * @sub.excample.com:8080
    * DNS 会解析成IP地址 
    * 连接是端口 到 端口的 
* path
    * pathname ->要访问的路径
    * search  -> 要搜索的资源 key value pair 
    * /p/a/t/h ? query = string 
    * query可以有多个key value 组成，
    * ？ 后面代码的是搜索或者查询参数
* hash
    * 锚点 # 

* server端 最关心path  

# Common used HTTP Methods
* GET ->获取数据  浏览器发送的所有请求，基本都是get请求
* Post -> 数据添加
* PUT -> 更新数据,完整的数据替换
* DELETE -> 删除数据
* PATCH -> 更新数据，只更新部分数据
### HTTP 报文 / HTTP Headers
* HTTP headers allow the client and the server to pass additional information with the request or the response.
* An HTTP header consists of its case-insensitive name followed byu a colon':', then by its value (without line breaks).
* 参考文献：https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Messages
* curl -v https://www.google.com.au ->在mac liunx里面是默认安装的，windows没有
* DEV tools
* postman

## 请求格式
* 协议是让client{browser, server,commond line} 、 server之间有个良好的通信
* request: 
    * METHOD PATH PROTOCOL
    * >GET/HTTP/2 -> 发送方告知server用hettp2通信，服务器支持的话，请求可以成功
    * >Host: www.gogole.com / HEADER key : HEADER VALUE
    * >User-Agent: curl/7.6.4 ->访问server的时候，使用的是什么工具
    * >Accept:*/*  告诉请求方，接收什么格式的数据 ; */*接收所有类型的数据
    * > 空行 >代表request部分到此结束
* 小于符号是response部分
    * <HTTP/2 200 
    * 空行代表response结束
* body
    * 返回google页面的html内容

### Some common used HTTP Headers
* Content-Type: text/html
* Allow: GET,PUT,POST -> server 返回的，告诉请求方支持那些操作 /preflight 预请求
* Referer -> 告诉信息收集类的网站，告诉用户是从什么平台来的。
* User-Agent 
* Authorization
* Access-Control-Allow-Origin
    * 跨域访问造成的
    * Access to XMLHttpRequest
    * Reading https://dev.to/sandeepkumardev/fix-the-cors-and-how-the-access-control-allow-origin-header-works-17el


# REST servers
* Representational state transfer (REST) or RESTful web service is a way of providing interoperability between computer system on the internet. REST-compliant web services allow requesting system to access and manipulate textual representations of Web Resources using a uniform and predefined set of stateless operations. 
* 
*  发送不同类型的请求，通过get post put delete patch 标识

* CRUD 
    * Rest里面的操作，跟从数据库操作基本是一致的 


| 数据库操作类型 | 解释 | 对应的RESTful API | 
|---------------|-----------|-------------|
| GET  | -> 获取数据 | Read |
| POST | -> 数据添加 | Create| 
| PUT  | -> 更新数据，数据替换 | update
| Delete | -> 删除数据 | Delete |
| PATCH | -> 更新数据，只更新部分数据 | |

* format 
    * GET / books ->这个接口是取书籍的信息的 
    * 通过URL 大概知道，这个请求是做什么的 

* Rest目的 
    * 能够通过URL定位想要访问的资源
    * 通过HTTP method来描述想要进行的操作

* Stateless -> 无状态 
    * A, B / B, A is the same
    * 比如server可以记录一些登录状态； 现在的server 开发，基本都是无状态开发

# REST API 
* REST is a set of rules / standards/guidelines for how to build a web API. Since there are many way to do so, having an agreed upon system of structing an API saves time in kaking decisions when building one, and saves time in understanding how to use one. 
* RPC
* REST 是一系列的规定和标准，非硬性；类似best practise,建议像这个标准这样搭建API

## RESTful api 设计规范（建议）
1. versioning (版本)
    * examples.com/api/V1
    * examples.com/api/V2
    * examples.com/api/2/books (resources)
2. url里面尽量使用名词noun，不要使用动词,资源尽量使用复数 
    * GET /V1/books
    * GET/V1/getBooks (not recommended)
3. 保证 GET，不会对资源进行修改（污染）
    * GET /v1/books ->只读数据，而不做更改或者添加
4. url 推荐使用嵌套解构
    * 有个论坛，用户可以发帖，用户可以评论该帖子；posts对应所有的帖子、postID找到特定的ID；此帖子的评论
    * GET/posts/:postID / comments
    * : 代表是一个变量
    * GET/posts/{postID} / comments ; {}这个也是变量
    * GET/posts/post123 / comments
5. 对返回的数据进行分页（注意返回的大小）
    * 比如总共有1000个posts -用户可能不需要看这么多，浪费传输资源，返回时间较长
    * 把数据分成100页，每页10个
    * GET /v1/books ->10个数据
    * GET /v1/books?page=2&pageSize=100 ->第二页的100个数据
6. 使用正确的status code来表示返回结果
7. 尽量返回人性化的文本信息（特指错误信息）
    * {"error":"invalid password"}
    * X -> {"error":1001} // 返回error code之后，要去查帮助文档

## microservice /微服务
* 微服务是一种架构模式 
* 和登录相关的操作，单独放一个服务
* 和取书籍相关的操作，放另外一个服务
1. monolith server 
    * 所有东西都在一个服务里面，包括用户登录
    image.png

2. microservice
    * server 之间是通过请求的互相通信的 

#### API Autentication & Authorization 
* Autentication
    * Refer to verify who you are, so you need to use the usernane and password for authentication.
    * 验证你是谁；
    * 用户名密码 - > 返回一个token
* Authorization
    * Refers to what you can do, for example access, edit or delete permissions to some documents, and this happens after verification passes.
    * 验证你能做什么；比如酒店房卡
    * Token 决定你能做什么
