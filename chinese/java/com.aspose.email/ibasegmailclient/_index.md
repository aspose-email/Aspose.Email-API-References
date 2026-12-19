---
title: "IBaseGmailClient"
second_title: "Aspose.Email for Java API 参考"
description: "Gmail 客户端基类的接口"
type: docs
weight: 774
url: /zh/java/com.aspose.email/ibasegmailclient/
---

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public interface IBaseGmailClient extends System.IDisposable, Closeable
```

Gmail 客户端基类的接口
## 方法

| 方法 | 描述 |
| --- | --- |
| [close()](#close--) |  |
| [getAccessToken()](#getAccessToken--) | 获取或设置 OAuth 2.0 持有者令牌 |
| [getDefaultEmail()](#getDefaultEmail--) | 获取默认电子邮件地址 |
| [getProxy()](#getProxy--) | 获取或设置代理. |
| [getTimeout()](#getTimeout--) | 获取或设置在操作超时前等待的毫秒数. |
| [refreshToken()](#refreshToken--) | 刷新访问令牌 |
| [setAccessToken(String value)](#setAccessToken-java.lang.String-) | 获取或设置 OAuth 2.0 持有者令牌 |
| [setProxy(System.Net.IWebProxy value)](#setProxy-com.aspose.ms.System.Net.IWebProxy-) | 获取或设置代理. |
| [setTimeout(int value)](#setTimeout-int-) | 获取或设置在操作超时前等待的毫秒数. |
### close() {#close--}
```
public abstract void close()
```




### getAccessToken() {#getAccessToken--}
```
public abstract String getAccessToken()
```


获取或设置 OAuth 2.0 持有者令牌

**Returns:**
java.lang.String
### getDefaultEmail() {#getDefaultEmail--}
```
public abstract String getDefaultEmail()
```


获取默认电子邮件地址

**Returns:**
java.lang.String
### getProxy() {#getProxy--}
```
public abstract System.Net.IWebProxy getProxy()
```


获取或设置代理.

**Returns:**
com.aspose.ms.System.Net.IWebProxy
### getTimeout() {#getTimeout--}
```
public abstract int getTimeout()
```


获取或设置在操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。

**Returns:**
int
### refreshToken() {#refreshToken--}
```
public abstract void refreshToken()
```


刷新访问令牌

### setAccessToken(String value) {#setAccessToken-java.lang.String-}
```
public abstract void setAccessToken(String value)
```


获取或设置 OAuth 2.0 持有者令牌

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setProxy(System.Net.IWebProxy value) {#setProxy-com.aspose.ms.System.Net.IWebProxy-}
```
public abstract void setProxy(System.Net.IWebProxy value)
```


获取或设置代理.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.IWebProxy |  |

### setTimeout(int value) {#setTimeout-int-}
```
public abstract void setTimeout(int value)
```


获取或设置在操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

