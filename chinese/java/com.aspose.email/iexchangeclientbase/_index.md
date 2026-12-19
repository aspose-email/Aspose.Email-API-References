---
title: "IExchangeClientBase"
second_title: "Aspose.Email for Java API 参考"
description: "表示基础 Exchange 客户端的接口。"
type: docs
weight: 778
url: /zh/java/com.aspose.email/iexchangeclientbase/
---

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public interface IExchangeClientBase extends System.IDisposable, Closeable
```

表示基础 Exchange 客户端的接口。
## 方法

| 方法 | 描述 |
| --- | --- |
| [close()](#close--) |  |
| [getCredentials()](#getCredentials--) | 获取或设置凭据。 |
| [getProxy()](#getProxy--) | 获取或设置代理. |
| [getTimeout()](#getTimeout--) | 获取或设置在操作超时前等待的毫秒数. |
| [setCredentials(System.Net.ICredentials value)](#setCredentials-com.aspose.ms.System.Net.ICredentials-) | 获取或设置凭据。 |
| [setProxy(System.Net.WebProxy value)](#setProxy-com.aspose.ms.System.Net.WebProxy-) | 获取或设置代理. |
| [setTimeout(int value)](#setTimeout-int-) | 获取或设置在操作超时前等待的毫秒数. |
### close() {#close--}
```
public abstract void close()
```




### getCredentials() {#getCredentials--}
```
public abstract System.Net.ICredentials getCredentials()
```


获取或设置凭据。

**Returns:**
com.aspose.ms.System.Net.ICredentials
### getProxy() {#getProxy--}
```
public abstract System.Net.WebProxy getProxy()
```


获取或设置代理.

**Returns:**
com.aspose.ms.System.Net.WebProxy
### getTimeout() {#getTimeout--}
```
public abstract int getTimeout()
```


获取或设置在操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。

**Returns:**
int
### setCredentials(System.Net.ICredentials value) {#setCredentials-com.aspose.ms.System.Net.ICredentials-}
```
public abstract void setCredentials(System.Net.ICredentials value)
```


获取或设置凭据。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.ICredentials |  |

### setProxy(System.Net.WebProxy value) {#setProxy-com.aspose.ms.System.Net.WebProxy-}
```
public abstract void setProxy(System.Net.WebProxy value)
```


获取或设置代理.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.WebProxy |  |

### setTimeout(int value) {#setTimeout-int-}
```
public abstract void setTimeout(int value)
```


获取或设置在操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

