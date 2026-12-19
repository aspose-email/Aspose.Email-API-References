---
title: "HttpProxy"
second_title: "Aspose.Email for Java API 参考"
description: "HTTP 代理客户端。"
type: docs
weight: 316
url: /zh/java/com.aspose.email/httpproxy/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.Proxy](../../com.aspose.email/proxy)

**All Implemented Interfaces:**
com.aspose.ms.System.Net.IWebProxy
```
public class HttpProxy extends Proxy implements System.Net.IWebProxy
```

HTTP 代理客户端。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [HttpProxy(String address, int port)](#HttpProxy-java.lang.String-int-) | 初始化一个新的 [HttpProxy](../../com.aspose.email/httpproxy) 类实例，以在无身份验证的情况下连接到代理服务器。 |
| [HttpProxy(String address, int port, String username, String password)](#HttpProxy-java.lang.String-int-java.lang.String-java.lang.String-) | 初始化 [HttpProxy](../../com.aspose.email/httpproxy) 类的新实例，以使用定义的用户名和密码连接到代理服务器。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [dispose()](#dispose--) | 释放此实例并请求关闭底层的 TCP 连接。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAddress()](#getAddress--) | 代理服务器的域名或 IP 地址 |
| [getClass()](#getClass--) |  |
| [getCredentials()](#getCredentials--) | 用于向代理服务器提交进行身份验证的凭据。 |
| [getPassword()](#getPassword--) | 代理身份验证的密码 |
| [getPort()](#getPort--) | 代理服务器的端口号 |
| [getProxy(System.Uri destination)](#getProxy-com.aspose.ms.System.Uri-) |  |
| [getProxy(URI destination)](#getProxy-java.net.URI-) | 返回代理的 URI。 |
| [getStream(String address, int port)](#getStream-java.lang.String-int-) | 返回已配置的网络流，以通过代理服务器将数据传输到所需的主机。 |
| [getSupportedAuthenticationMethods()](#getSupportedAuthenticationMethods--) | 连接到 HTTP 代理的受支持身份验证方法 |
| [getUsername()](#getUsername--) | 代理身份验证的用户名 |
| [hashCode()](#hashCode--) |  |
| [isBypassed(System.Uri host)](#isBypassed-com.aspose.ms.System.Uri-) |  |
| [isBypassed(URI host)](#isBypassed-java.net.URI-) | 指示不应对指定的主机使用代理。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAddress(String value)](#setAddress-java.lang.String-) | 代理服务器的域名或 IP 地址 |
| [setCredentials(System.Net.ICredentials value)](#setCredentials-com.aspose.ms.System.Net.ICredentials-) | 用于向代理服务器提交进行身份验证的凭据。 |
| [setPassword(String value)](#setPassword-java.lang.String-) | 代理身份验证的密码 |
| [setPort(int value)](#setPort-int-) | 代理服务器的端口号 |
| [setSupportedAuthenticationMethods(byte value)](#setSupportedAuthenticationMethods-byte-) | 连接到 HTTP 代理的受支持身份验证方法 |
| [setUpStream(System.IO.Stream stream, String address, int port)](#setUpStream-com.aspose.ms.System.IO.Stream-java.lang.String-int-) | 配置代理服务器以将数据传输到目标主机。 |
| [setUsername(String value)](#setUsername-java.lang.String-) | 代理身份验证的用户名 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### HttpProxy(String address, int port) {#HttpProxy-java.lang.String-int-}
```
public HttpProxy(String address, int port)
```


初始化一个新的 [HttpProxy](../../com.aspose.email/httpproxy) 类实例，以在无身份验证的情况下连接到代理服务器。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 地址 | java.lang.String | 代理的域名或 IP 地址 |
| 端口 | int | 代理的端口号 |

### HttpProxy(String address, int port, String username, String password) {#HttpProxy-java.lang.String-int-java.lang.String-java.lang.String-}
```
public HttpProxy(String address, int port, String username, String password)
```


初始化 [HttpProxy](../../com.aspose.email/httpproxy) 类的新实例，以使用定义的用户名和密码连接到代理服务器。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 地址 | java.lang.String | 代理的域名或 IP 地址 |
| 端口 | int | 代理的端口号 |
| username | java.lang.String | 用于身份验证的用户名 |
| 密码 | java.lang.String | 用于身份验证的密码 |

### dispose() {#dispose--}
```
public void dispose()
```


释放此实例并请求关闭底层的 TCP 连接。

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAddress() {#getAddress--}
```
public final String getAddress()
```


代理服务器的域名或 IP 地址

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCredentials() {#getCredentials--}
```
public final System.Net.ICredentials getCredentials()
```


用于向代理服务器提交进行身份验证的凭据。

**Returns:**
com.aspose.ms.System.Net.ICredentials
### getPassword() {#getPassword--}
```
public final String getPassword()
```


代理身份验证的密码

**Returns:**
java.lang.String
### getPort() {#getPort--}
```
public final int getPort()
```


代理服务器的端口号

**Returns:**
int
### getProxy(System.Uri destination) {#getProxy-com.aspose.ms.System.Uri-}
```
public System.Uri getProxy(System.Uri destination)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 目标 | com.aspose.ms.System.Uri |  |

**Returns:**
com.aspose.ms.System.Uri
### getProxy(URI destination) {#getProxy-java.net.URI-}
```
public URI getProxy(URI destination)
```


返回代理的 URI。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 目标 | java.net.URI | 指定请求的 Internet 资源的 System.Uri。 |

**Returns:**
java.net.URI - 包含用于联系目标的代理 URI 的 System.Uri 实例。
### getStream(String address, int port) {#getStream-java.lang.String-int-}
```
public System.IO.Stream getStream(String address, int port)
```


返回已配置的网络流，以通过代理服务器将数据传输到所需的主机。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 地址 | java.lang.String | 我们想要联系的主机的域名 |
| 端口 | int | 我们想要联系的主机的端口号 |

**Returns:**
com.aspose.ms.System.IO.Stream - 返回配置的网络流，以通过代理服务器连接所需的主机。
### getSupportedAuthenticationMethods() {#getSupportedAuthenticationMethods--}
```
public final byte getSupportedAuthenticationMethods()
```


连接到 HTTP 代理的受支持身份验证方法

**Returns:**
字节
### getUsername() {#getUsername--}
```
public final String getUsername()
```


代理身份验证的用户名

**Returns:**
java.lang.String
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isBypassed(System.Uri host) {#isBypassed-com.aspose.ms.System.Uri-}
```
public boolean isBypassed(System.Uri host)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | com.aspose.ms.System.Uri |  |

**Returns:**
boolean
### isBypassed(URI host) {#isBypassed-java.net.URI-}
```
public boolean isBypassed(URI host)
```


指示不应对指定的主机使用代理。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.net.URI | 用于检查是否使用代理的主机的 System.Uri。 |

**Returns:**
boolean - 如果不应对主机使用代理服务器则为 true；否则为 false。
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setAddress(String value) {#setAddress-java.lang.String-}
```
public final void setAddress(String value)
```


代理服务器的域名或 IP 地址

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setCredentials(System.Net.ICredentials value) {#setCredentials-com.aspose.ms.System.Net.ICredentials-}
```
public final void setCredentials(System.Net.ICredentials value)
```


用于向代理服务器提交进行身份验证的凭据。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.ICredentials |  |

### setPassword(String value) {#setPassword-java.lang.String-}
```
public final void setPassword(String value)
```


代理身份验证的密码

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setPort(int value) {#setPort-int-}
```
public final void setPort(int value)
```


代理服务器的端口号

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setSupportedAuthenticationMethods(byte value) {#setSupportedAuthenticationMethods-byte-}
```
public final void setSupportedAuthenticationMethods(byte value)
```


连接到 HTTP 代理的受支持身份验证方法

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | 字节 |  |

### setUpStream(System.IO.Stream stream, String address, int port) {#setUpStream-com.aspose.ms.System.IO.Stream-java.lang.String-int-}
```
public void setUpStream(System.IO.Stream stream, String address, int port)
```


配置代理服务器以将数据传输到目标主机。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream | 连接到代理服务器的流。 |
| 地址 | java.lang.String | 我们想要联系的目标主机的网络地址 |
| 端口 | int | 我们想要联系的目标主机的端口号 |

### setUsername(String value) {#setUsername-java.lang.String-}
```
public final void setUsername(String value)
```


代理身份验证的用户名

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

