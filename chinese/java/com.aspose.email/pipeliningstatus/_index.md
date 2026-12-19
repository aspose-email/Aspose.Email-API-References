---
title: "PipeliningStatus"
second_title: "Aspose.Email for Java API 参考"
description: "定义邮件客户端的流水线状态。"
type: docs
weight: 596
url: /zh/java/com.aspose.email/pipeliningstatus/
---

**Inheritance:**
java.lang.Object
```
public class PipeliningStatus
```

定义邮件客户端的流水线状态。
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getClientMode()](#getClientMode--) | 获取或设置一个值，以定义邮件客户端如何支持管道。 |
| [getPipeliningEnabled()](#getPipeliningEnabled--) | 获取一个值，用于定义管道模式是否已启用。 |
| [getSupportedByServer()](#getSupportedByServer--) | 获取一个值，指示服务器是否支持管道模式。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setClientMode(int value)](#setClientMode-int-) | 获取或设置一个值，以定义邮件客户端如何支持管道。 |
| [toString()](#toString--) | 返回表示当前对象的字符串。 |
| [to_Boolean()](#to-Boolean--) | 将 [PipeliningStatus](../../com.aspose.email/pipeliningstatus) 对象转换为布尔值。 |
| [to_Boolean(PipeliningStatus status)](#to-Boolean-com.aspose.email.PipeliningStatus-) | 将 [PipeliningStatus](../../com.aspose.email/pipeliningstatus) 对象转换为布尔值。 |
| [to_PipeliningMode(PipeliningStatus status)](#to-PipeliningMode-com.aspose.email.PipeliningStatus-) | 将 [PipeliningStatus](../../com.aspose.email/pipeliningstatus) 对象转换。 |
| [to_PipeliningStatus(boolean mode)](#to-PipeliningStatus-boolean-) | 将布尔值转换为 [PipeliningStatus](../../com.aspose.email/pipeliningstatus) 对象。 |
| [to_PipeliningStatus(int mode)](#to-PipeliningStatus-int-) | 将 [PipeliningMode](../../com.aspose.email/pipeliningmode) 值转换为 [PipeliningStatus](../../com.aspose.email/pipeliningstatus) 对象。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getClientMode() {#getClientMode--}
```
public final int getClientMode()
```


获取或设置一个值，以定义邮件客户端如何支持管道。

**Returns:**
int
### getPipeliningEnabled() {#getPipeliningEnabled--}
```
public final boolean getPipeliningEnabled()
```


获取一个值，用于定义管道模式是否已启用。

**Returns:**
boolean
### getSupportedByServer() {#getSupportedByServer--}
```
public final boolean getSupportedByServer()
```


获取一个值，指示服务器是否支持管道模式。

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




### setClientMode(int value) {#setClientMode-int-}
```
public final void setClientMode(int value)
```


获取或设置一个值，以定义邮件客户端如何支持管道。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### toString() {#toString--}
```
public String toString()
```


返回表示当前对象的字符串。

**Returns:**
java.lang.String - 表示当前对象的字符串。
### to_Boolean() {#to-Boolean--}
```
public boolean to_Boolean()
```


将 [PipeliningStatus](../../com.aspose.email/pipeliningstatus) 对象转换为布尔值。

**Returns:**
boolean - 如果使用管道则返回 true，否则返回 false。
### to_Boolean(PipeliningStatus status) {#to-Boolean-com.aspose.email.PipeliningStatus-}
```
public static boolean to_Boolean(PipeliningStatus status)
```


将 [PipeliningStatus](../../com.aspose.email/pipeliningstatus) 对象转换为布尔值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| status | [PipeliningStatus](../../com.aspose.email/pipeliningstatus) | [PipeliningStatus](../../com.aspose.email/pipeliningstatus) 对象用于转换。 |

**Returns:**
boolean - 如果使用管道则返回 true，否则返回 false。
### to_PipeliningMode(PipeliningStatus status) {#to-PipeliningMode-com.aspose.email.PipeliningStatus-}
```
public static int to_PipeliningMode(PipeliningStatus status)
```


将 [PipeliningStatus](../../com.aspose.email/pipeliningstatus) 对象转换。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| status | [PipeliningStatus](../../com.aspose.email/pipeliningstatus) | 一个 PipeliningStatus 值。 |

**Returns:**
int - 一个 PipeliningMode 值。
### to_PipeliningStatus(boolean mode) {#to-PipeliningStatus-boolean-}
```
public static PipeliningStatus to_PipeliningStatus(boolean mode)
```


将布尔值转换为 [PipeliningStatus](../../com.aspose.email/pipeliningstatus) 对象。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 模式 | boolean | 如果必须使用管道则为 true，否则为 false。 |

**Returns:**
[PipeliningStatus](../../com.aspose.email/pipeliningstatus) - Returns [PipeliningStatus](../../com.aspose.email/pipeliningstatus) object
### to_PipeliningStatus(int mode) {#to-PipeliningStatus-int-}
```
public static PipeliningStatus to_PipeliningStatus(int mode)
```


将 [PipeliningMode](../../com.aspose.email/pipeliningmode) 值转换为 [PipeliningStatus](../../com.aspose.email/pipeliningstatus) 对象。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mode | int | [PipeliningMode](../../com.aspose.email/pipeliningmode) 值用于转换。 |

**Returns:**
[PipeliningStatus](../../com.aspose.email/pipeliningstatus) - Returns [PipeliningStatus](../../com.aspose.email/pipeliningstatus) object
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

