**1.  传输流程**   
1.1 ：地址解析  
如用客户端浏览器请求这个页面：http://localhost.com:8080/index.htm 从中分解出协议名、主机名、端口、对象路径等部分，对于我们的这个地址，解析得到的结果如下：   
协议名：http  
主机名：localhost.com  
端口：8080  
对象路径：/index.htm   
在这一步，需要域名系统 DNS 解析域名 localhost.com,得主机的 IP 地址。   

1.2 ： 封装 HTTP 请求数据包   
把以上部分结合本机自己的信息，封装成一个 HTTP 请求数据包  

1.3 ： 封装成 TCP 包并建立连接   
封装成 TCP 包，建立 TCP 连接（TCP 的三次握手）   

1.4 ： 客户机发送请求命   
4）客户机发送请求命令：建立连接后，客户机发送一个请求给服务器，请求方式的格式为：统一资源标识符（URL）、协议版本号，后边是 MIME 信息包括请求修饰符、客户机信息和可内容。  

1.5 ： 服务器响应   
服务器接到请求后，给予相应的响应信息，其格式为一个状态行，包括信息的协议版本号、一个成功或错误的代码，后边是 MIME 信息包括服务器信息、实体信息和可能的内容。  

1.6 ： 服务器关闭 TCP 连接  
服务器关闭 TCP 连接：一般情况下，一旦 Web 服务器向浏览器发送了请求数据，它就要关闭 TCP 连接，然后如果浏览器或者服务器在其头信息加入了这行代码 Connection:keep-alive，TCP 连接在发送后将仍然保持打开状态，于是，浏览器可以继续通过相同的连接发送请求。保持连接节省了为每个请求建立新连接所需的时间，还节约了网络带宽。  
![](https://note.youdao.com/yws/public/resource/f2a608a63ed29c11d511b3a40a9710ae/xmlnote/A9E411DBE6E4470D80B89171F7B67250/1521)  

**2.  HTTP  状态**  
![](https://note.youdao.com/yws/public/resource/f2a608a63ed29c11d511b3a40a9710ae/xmlnote/BC0B317267FA443BA7F6557EF3A7A8D3/1525)
![](https://note.youdao.com/yws/public/resource/f2a608a63ed29c11d511b3a40a9710ae/xmlnote/C0D2BD8E136D4E4C95FD169BC5F77DB0/1531)
![](https://note.youdao.com/yws/public/resource/f2a608a63ed29c11d511b3a40a9710ae/xmlnote/9213CBDBB96B45C78B8463E64856708D/1529)

**3.  HTTPS**  
HTTPS（全称：Hypertext Transfer Protocol over Secure Socket Layer），是以安全为目标的HTTP 通道，简单讲是 HTTP 的安全版。即 HTTP 下加入 SSL 层，HTTPS 的安全基础是 SSL。其所用的端口号是 443。 过程大致如下：  
建立连接获取证书  
1） SSL 客户端通过 TCP 和服务器建立连接之后（443 端口），并且在一般的 tcp 连接协商（握手）过程中请求证书。即客户端发出一个消息给服务器，这个消息里面包含了自己可实现的算法列表和其它一些需要的消息，SSL 的服务器端会回应一个数据包，这里面确定了这次通信所需要的算法，然后服务器向客户端返回证书。（证书里面包含了服务器信息：域名。申请证书的公司，公共秘钥）。
证书验证  
2） Client 在收到服务器返回的证书后，判断签发这个证书的公共签发机构，并使用这个机构的公共秘钥确认签名是否有效，客户端还会确保证书中列出的域名就是它正在连接的域名。  
数据加密和传输  
3） 如果确认证书有效，那么生成对称秘钥并使用服务器的公共秘钥进行加密。然后发送给服务器，服务器使用它的私钥对它进行解密，这样两台计算机可以开始进行对称加密进行通信。  
![](https://note.youdao.com/yws/public/resource/f2a608a63ed29c11d511b3a40a9710ae/xmlnote/4BA0B157F46C44A4B3D49726EC1826CF/1535)