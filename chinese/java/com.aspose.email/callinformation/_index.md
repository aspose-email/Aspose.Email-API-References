---
title: "CallInformation"
second_title: "Aspose.Email for Java API 参考"
description: "电话呼叫信息"
type: docs
weight: 101
url: /zh/java/com.aspose.email/callinformation/
---

**Inheritance:**
java.lang.Object
```
public class CallInformation
```

电话呼叫信息
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCallState()](#getCallState--) | 电话呼叫状态。 |
| [getClass()](#getClass--) |  |
| [getFailureCause()](#getFailureCause--) | 连接失败原因 |
| [getSIPResponse()](#getSIPResponse--) | SIP 响应 |
| [getSIPResponseCode()](#getSIPResponseCode--) | SIP 响应代码 此列表详细说明了截至 2013 年 4 月 18 日在 IETF RFC 中定义并在 IANA 注册的所有 SIP 响应代码。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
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
### getCallState() {#getCallState--}
```
public final int getCallState()
```


电话呼叫状态。

**Returns:**
int
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFailureCause() {#getFailureCause--}
```
public final int getFailureCause()
```


连接失败原因

**Returns:**
int
### getSIPResponse() {#getSIPResponse--}
```
public final String getSIPResponse()
```


SIP 响应

**Returns:**
java.lang.String
### getSIPResponseCode() {#getSIPResponseCode--}
```
public final int getSIPResponseCode()
```


SIP 响应代码 此列表详细说明了截至 2013 年 4 月 18 日在 IETF RFC 中定义并在 IANA 注册的所有 SIP 响应代码。它还包括在已废弃的 SIP RFC（特别是 RFC 2543）中定义的 SIP 响应代码，这些代码因此未在 IANA 注册；这些已明确标注。 1xx\\u2014临时响应 2xx\\u2014成功响应 3xx\\u2014重定向响应 4xx\\u2014客户端错误响应 5xx\\u2014服务器错误响应 6xx\\u2014全局错误响应

**Returns:**
int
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

