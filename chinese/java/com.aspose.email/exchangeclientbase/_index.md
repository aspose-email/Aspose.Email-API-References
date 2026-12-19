---
title: "ExchangeClientBase"
second_title: "Aspose.Email for Java API 参考"
description: "提供用于访问 MS Exchange Server 的抽象基类。"
type: docs
weight: 198
url: /zh/java/com.aspose.email/exchangeclientbase/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.email.IExchangeClientBase](../../com.aspose.email/iexchangeclientbase)
```
public abstract class ExchangeClientBase implements IExchangeClientBase
```

提供用于访问 MS Exchange Server 的抽象基类。
## 方法

| 方法 | 描述 |
| --- | --- |
| [close()](#close--) |  |
| [dispose()](#dispose--) | 执行应用程序定义的任务，以释放、释放或重置非托管资源。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCredentials()](#getCredentials--) | 获取或设置凭据 |
| [getLogFileName()](#getLogFileName--) | 获取或设置日志文件名 |
| [getMailboxUri()](#getMailboxUri--) | 获取或设置邮箱 URI |
| [getProxy()](#getProxy--) | 获取或设置代理. |
| [getTimeout()](#getTimeout--) | 获取或设置在操作超时前等待的毫秒数. |
| [getUseDateInLogFileName()](#getUseDateInLogFileName--) | 获取或设置一个值，指示是否需要在日志文件名中使用日期。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [resetLogSettings()](#resetLogSettings--) | 将日志设置重置为默认值. |
| [setCommonLogFileName(String value)](#setCommonLogFileName-java.lang.String-) | 为所有会话设置日志文件名. |
| [setCredentials(System.Net.ICredentials value)](#setCredentials-com.aspose.ms.System.Net.ICredentials-) | 获取或设置凭据 |
| [setLogFileName(String value)](#setLogFileName-java.lang.String-) | 获取或设置日志文件名 |
| [setMailboxUri(String value)](#setMailboxUri-java.lang.String-) | 获取或设置邮箱 URI |
| [setProxy(System.Net.WebProxy value)](#setProxy-com.aspose.ms.System.Net.WebProxy-) | 获取或设置代理. |
| [setTimeout(int value)](#setTimeout-int-) | 获取或设置在操作超时前等待的毫秒数. |
| [setUseDateInLogFileName(boolean value)](#setUseDateInLogFileName-boolean-) | 获取或设置一个值，指示是否需要在日志文件名中使用日期。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### close() {#close--}
```
public void close()
```




### dispose() {#dispose--}
```
public void dispose()
```


执行应用程序定义的任务，以释放、释放或重置非托管资源。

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
### getCredentials() {#getCredentials--}
```
public System.Net.ICredentials getCredentials()
```


获取或设置凭据

值: ICredentials

**Returns:**
com.aspose.ms.System.Net.ICredentials
### getLogFileName() {#getLogFileName--}
```
public final String getLogFileName()
```


获取或设置日志文件名

**Returns:**
java.lang.String
### getMailboxUri() {#getMailboxUri--}
```
public String getMailboxUri()
```


获取或设置邮箱 URI

值：邮箱的 Uri

**Returns:**
java.lang.String
### getProxy() {#getProxy--}
```
public System.Net.WebProxy getProxy()
```


获取或设置代理.

**Returns:**
com.aspose.ms.System.Net.WebProxy
### getTimeout() {#getTimeout--}
```
public int getTimeout()
```


获取或设置在操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。

值：超时（毫秒）

**Returns:**
int
### getUseDateInLogFileName() {#getUseDateInLogFileName--}
```
public final boolean getUseDateInLogFileName()
```


获取或设置一个值，指示是否需要在日志文件名中使用日期。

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




### resetLogSettings() {#resetLogSettings--}
```
public final void resetLogSettings()
```


将日志设置重置为默认值.

### setCommonLogFileName(String value) {#setCommonLogFileName-java.lang.String-}
```
public static void setCommonLogFileName(String value)
```


为所有会话设置日志文件名.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String | 日志文件名。 |

### setCredentials(System.Net.ICredentials value) {#setCredentials-com.aspose.ms.System.Net.ICredentials-}
```
public void setCredentials(System.Net.ICredentials value)
```


获取或设置凭据

值: ICredentials

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.ICredentials |  |

### setLogFileName(String value) {#setLogFileName-java.lang.String-}
```
public final void setLogFileName(String value)
```


获取或设置日志文件名

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setMailboxUri(String value) {#setMailboxUri-java.lang.String-}
```
public void setMailboxUri(String value)
```


获取或设置邮箱 URI

值：邮箱的 Uri

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setProxy(System.Net.WebProxy value) {#setProxy-com.aspose.ms.System.Net.WebProxy-}
```
public void setProxy(System.Net.WebProxy value)
```


获取或设置代理.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.WebProxy |  |

### setTimeout(int value) {#setTimeout-int-}
```
public void setTimeout(int value)
```


获取或设置在操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。

值：超时（毫秒）

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setUseDateInLogFileName(boolean value) {#setUseDateInLogFileName-boolean-}
```
public final void setUseDateInLogFileName(boolean value)
```


获取或设置一个值，指示是否需要在日志文件名中使用日期。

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

