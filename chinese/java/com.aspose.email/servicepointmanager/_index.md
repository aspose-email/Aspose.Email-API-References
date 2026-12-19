---
title: "ServicePointManager"
second_title: "Aspose.Email for Java API 参考"
description: "管理 ServicePoint 对象的集合。"
type: docs
weight: 667
url: /zh/java/com.aspose.email/servicepointmanager/
---

**Inheritance:**
java.lang.Object
```
public class ServicePointManager
```

管理 ServicePoint 对象的集合。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ServicePointManager()](#ServicePointManager--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDefaultConnectionLimit()](#getDefaultConnectionLimit--) | 获取或设置 ServicePoint 对象允许的最大并发连接数。 |
| [getExpect100Continue()](#getExpect100Continue--) | 获取或设置一个布尔值，以确定是否使用 100-Continue 行为。 |
| [getMaxServicePointIdleTime()](#getMaxServicePointIdleTime--) | 获取或设置 ServicePoint 对象的最大空闲时间。 |
| [getMaxServicePoints()](#getMaxServicePoints--) | 获取或设置任意时刻要维护的 ServicePoint 对象的最大数量。 |
| [getSecurityProtocol()](#getSecurityProtocol--) |  |
| [getUseNagleAlgorithm()](#getUseNagleAlgorithm--) | 确定此 ServicePointManager 对象管理的服务点是否使用 Nagle 算法。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDefaultConnectionLimit(int value)](#setDefaultConnectionLimit-int-) | 获取或设置 ServicePoint 对象允许的最大并发连接数。 |
| [setExpect100Continue(boolean value)](#setExpect100Continue-boolean-) | 获取或设置一个布尔值，以确定是否使用 100-Continue 行为。 |
| [setMaxServicePointIdleTime(int value)](#setMaxServicePointIdleTime-int-) | 获取或设置 ServicePoint 对象的最大空闲时间。 |
| [setMaxServicePoints(int value)](#setMaxServicePoints-int-) | 获取或设置任意时刻要维护的 ServicePoint 对象的最大数量。 |
| [setSecurityProtocol(int value)](#setSecurityProtocol-int-) |  |
| [setTcpKeepAlive(boolean enabled, int keepAliveTime, int keepAliveInterval)](#setTcpKeepAlive-boolean-int-int-) | 启用或禁用 TCP 连接上的 keep-alive 选项。 |
| [setUseNagleAlgorithm(boolean value)](#setUseNagleAlgorithm-boolean-) | 确定此 ServicePointManager 对象管理的服务点是否使用 Nagle 算法。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ServicePointManager() {#ServicePointManager--}
```
public ServicePointManager()
```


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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDefaultConnectionLimit() {#getDefaultConnectionLimit--}
```
public static int getDefaultConnectionLimit()
```


获取或设置 ServicePoint 对象允许的最大并发连接数。

**Returns:**
int
### getExpect100Continue() {#getExpect100Continue--}
```
public static boolean getExpect100Continue()
```


获取或设置一个布尔值，以确定是否使用 100-Continue 行为。

**Returns:**
boolean
### getMaxServicePointIdleTime() {#getMaxServicePointIdleTime--}
```
public static int getMaxServicePointIdleTime()
```


获取或设置 ServicePoint 对象的最大空闲时间。

**Returns:**
int
### getMaxServicePoints() {#getMaxServicePoints--}
```
public static int getMaxServicePoints()
```


获取或设置任意时刻要维护的 ServicePoint 对象的最大数量。

**Returns:**
int
### getSecurityProtocol() {#getSecurityProtocol--}
```
public static int getSecurityProtocol()
```




**Returns:**
int
### getUseNagleAlgorithm() {#getUseNagleAlgorithm--}
```
public static boolean getUseNagleAlgorithm()
```


确定此 ServicePointManager 对象管理的服务点是否使用 Nagle 算法。

**Returns:**
boolean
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




### setDefaultConnectionLimit(int value) {#setDefaultConnectionLimit-int-}
```
public static void setDefaultConnectionLimit(int value)
```


获取或设置 ServicePoint 对象允许的最大并发连接数。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setExpect100Continue(boolean value) {#setExpect100Continue-boolean-}
```
public static void setExpect100Continue(boolean value)
```


获取或设置一个布尔值，以确定是否使用 100-Continue 行为。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setMaxServicePointIdleTime(int value) {#setMaxServicePointIdleTime-int-}
```
public static void setMaxServicePointIdleTime(int value)
```


获取或设置 ServicePoint 对象的最大空闲时间。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setMaxServicePoints(int value) {#setMaxServicePoints-int-}
```
public static void setMaxServicePoints(int value)
```


获取或设置任意时刻要维护的 ServicePoint 对象的最大数量。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setSecurityProtocol(int value) {#setSecurityProtocol-int-}
```
public static void setSecurityProtocol(int value)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setTcpKeepAlive(boolean enabled, int keepAliveTime, int keepAliveInterval) {#setTcpKeepAlive-boolean-int-int-}
```
public static void setTcpKeepAlive(boolean enabled, int keepAliveTime, int keepAliveInterval)
```


启用或禁用 TCP 连接上的 keep-alive 选项。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 已启用 | boolean | 如果设置为 true，则会使用指定的 keepAliveTime 和 keepAliveInterval 值来启用 TCP 连接上的 TCP keep-alive 选项。 |
| keepAliveTime | int | 指定在没有活动的情况下，直到发送第一个 keep-alive 包之前的超时时间（毫秒）。 |
| keepAliveInterval | int | 指定在未收到确认的情况下，连续 keep-alive 包之间的间隔时间（毫秒）。 |

### setUseNagleAlgorithm(boolean value) {#setUseNagleAlgorithm-boolean-}
```
public static void setUseNagleAlgorithm(boolean value)
```


确定此 ServicePointManager 对象管理的服务点是否使用 Nagle 算法。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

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

