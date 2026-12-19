---
title: "SocksProxy"
second_title: "Aspose.Email for Java API 参考"
description: "SOCKS 代理客户端。"
type: docs
weight: 682
url: /zh/java/com.aspose.email/socksproxy/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.Proxy](../../com.aspose.email/proxy)
```
public class SocksProxy extends Proxy
```

SOCKS 代理客户端。协议支持的版本为 SOCKS4 和 SOCKS5。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [SocksProxy(String address, int port)](#SocksProxy-java.lang.String-int-) | 初始化 [SocksProxy](../../com.aspose.email/socksproxy) 类的新实例，以在不进行身份验证的情况下连接到 SOCKS4 服务器。 |
| [SocksProxy(String address, int port, byte version)](#SocksProxy-java.lang.String-int-byte-) | 初始化 [SocksProxy](../../com.aspose.email/socksproxy) 类的新实例，以在不进行身份验证的情况下连接到 SOCKS4 或 SOCKS5 服务器。 |
| [SocksProxy(String address, int port, String userID)](#SocksProxy-java.lang.String-int-java.lang.String-) | 初始化 [SocksProxy](../../com.aspose.email/socksproxy) 类的新实例，以在不进行身份验证的情况下连接到 SOCKS4 服务器。 |
| [SocksProxy(String address, int port, String username, String password)](#SocksProxy-java.lang.String-int-java.lang.String-java.lang.String-) | 初始化 [SocksProxy](../../com.aspose.email/socksproxy) 类的新实例，以使用已定义的用户名和密码连接到 SOCKS5 服务器。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [dispose()](#dispose--) | 释放此实例并请求关闭底层的 TCP 连接。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAddress()](#getAddress--) | 代理服务器的域名或 IP 地址 |
| [getClass()](#getClass--) |  |
| [getPassword()](#getPassword--) | 代理身份验证的密码 |
| [getPort()](#getPort--) | 代理服务器的端口号 |
| [getStream(String address, int port)](#getStream-java.lang.String-int-) | 返回已配置的网络流，以通过代理服务器将数据传输到所需的主机。 |
| [getSupportedAuthenticationMethods()](#getSupportedAuthenticationMethods--) | 连接到 SOCKS 服务器的支持的身份验证方法 |
| [getUsername()](#getUsername--) | 代理身份验证的用户名 |
| [getVersion()](#getVersion--) | 所需的 SOCKS 服务器版本。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAddress(String value)](#setAddress-java.lang.String-) | 代理服务器的域名或 IP 地址 |
| [setPassword(String value)](#setPassword-java.lang.String-) | 代理身份验证的密码 |
| [setPort(int value)](#setPort-int-) | 代理服务器的端口号 |
| [setSupportedAuthenticationMethods(byte value)](#setSupportedAuthenticationMethods-byte-) | 连接到 SOCKS 服务器的支持的身份验证方法 |
| [setUpStream(System.IO.Stream stream, String address, int port)](#setUpStream-com.aspose.ms.System.IO.Stream-java.lang.String-int-) | 配置代理服务器以将数据传输到目标主机。 |
| [setUsername(String value)](#setUsername-java.lang.String-) | 代理身份验证的用户名 |
| [setVersion(byte value)](#setVersion-byte-) | 所需的 SOCKS 服务器版本。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### SocksProxy(String address, int port) {#SocksProxy-java.lang.String-int-}
```
public SocksProxy(String address, int port)
```


初始化 [SocksProxy](../../com.aspose.email/socksproxy) 类的新实例，以在不进行身份验证的情况下连接到 SOCKS4 服务器。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 地址 | java.lang.String | 代理的域名或 IP 地址 |
| 端口 | int | 代理的端口号 |

### SocksProxy(String address, int port, byte version) {#SocksProxy-java.lang.String-int-byte-}
```
public SocksProxy(String address, int port, byte version)
```


初始化 [SocksProxy](../../com.aspose.email/socksproxy) 类的新实例，以在不进行身份验证的情况下连接到 SOCKS4 或 SOCKS5 服务器。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 地址 | java.lang.String | 代理的域名或 IP 地址 |
| 端口 | int | 代理的端口号 |
| version | 字节 | 所需的 SOCKS 服务器版本。 |

### SocksProxy(String address, int port, String userID) {#SocksProxy-java.lang.String-int-java.lang.String-}
```
public SocksProxy(String address, int port, String userID)
```


初始化 [SocksProxy](../../com.aspose.email/socksproxy) 类的新实例，以在不进行身份验证的情况下连接到 SOCKS4 服务器。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 地址 | java.lang.String | 代理的域名或 IP 地址 |
| 端口 | int | 代理的端口号 |
| 用户ID | java.lang.String | Socks4 身份识别协议 (RFC 1413) 的用户ID |

### SocksProxy(String address, int port, String username, String password) {#SocksProxy-java.lang.String-int-java.lang.String-java.lang.String-}
```
public SocksProxy(String address, int port, String username, String password)
```


初始化 [SocksProxy](../../com.aspose.email/socksproxy) 类的新实例，以使用已定义的用户名和密码连接到 SOCKS5 服务器。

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


连接到 SOCKS 服务器的支持的身份验证方法

**Returns:**
字节
### getUsername() {#getUsername--}
```
public final String getUsername()
```


代理身份验证的用户名

**Returns:**
java.lang.String
### getVersion() {#getVersion--}
```
public final byte getVersion()
```


所需的 SOCKS 服务器版本。

**Returns:**
字节
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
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


连接到 SOCKS 服务器的支持的身份验证方法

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

### setVersion(byte value) {#setVersion-byte-}
```
public final void setVersion(byte value)
```


所需的 SOCKS 服务器版本。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | 字节 |  |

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

