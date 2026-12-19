---
title: "Proxy"
second_title: "Aspose.Email for Java API 参考"
description: "基础代理客户端。"
type: docs
weight: 611
url: /zh/java/com.aspose.email/proxy/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public abstract class Proxy implements System.IDisposable
```

基础代理客户端。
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
| [getUsername()](#getUsername--) | 代理身份验证的用户名 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAddress(String value)](#setAddress-java.lang.String-) | 代理服务器的域名或 IP 地址 |
| [setPassword(String value)](#setPassword-java.lang.String-) | 代理身份验证的密码 |
| [setPort(int value)](#setPort-int-) | 代理服务器的端口号 |
| [setUsername(String value)](#setUsername-java.lang.String-) | 代理身份验证的用户名 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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

