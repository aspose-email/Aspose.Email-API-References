---
title: "GmailClient"
second_title: "Aspose.Email for Java API 参考"
description: "Gmail 客户端的基类。"
type: docs
weight: 280
url: /zh/java/com.aspose.email/gmailclient/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.email.IBaseGmailClient](../../com.aspose.email/ibasegmailclient)
```
public abstract class GmailClient implements IBaseGmailClient
```

Gmail 客户端的基类。
## 方法

| 方法 | 描述 |
| --- | --- |
| [close()](#close--) |  |
| [dispose()](#dispose--) | 执行应用程序定义的任务，以释放、释放或重置非托管资源。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAccessToken()](#getAccessToken--) | 获取或设置 OAuth 2.0 访问令牌。如果设置了刷新令牌，将自动生成访问令牌。 |
| [getClass()](#getClass--) |  |
| [getDefaultEmail()](#getDefaultEmail--) | 获取或设置默认电子邮件地址 |
| [getDefaultTimeout()](#getDefaultTimeout--) | 获取或设置 ActiveSync 客户端实例的默认超时时间值。默认值为 100,000 毫秒（100 秒）。 |
| [getInstance(String accessToken, System.Net.IWebProxy proxy, String defaultEmail)](#getInstance-java.lang.String-com.aspose.ms.System.Net.IWebProxy-java.lang.String-) | 获取 Gmail 客户端实例 |
| [getInstance(String accessToken, String defaultEmail)](#getInstance-java.lang.String-java.lang.String-) | 获取 Gmail 客户端实例 |
| [getInstance(String clientId, String clientSecret, String refreshToken, System.Net.IWebProxy proxy, String defaultEmail)](#getInstance-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.Net.IWebProxy-java.lang.String-) | 获取 Gmail 客户端实例 |
| [getInstance(String clientId, String clientSecret, String refreshToken, String defaultEmail)](#getInstance-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | 获取 Gmail 客户端实例 |
| [getProxy()](#getProxy--) | 获取或设置代理. |
| [getTimeout()](#getTimeout--) | 获取或设置在操作超时前等待的毫秒数. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [refreshToken()](#refreshToken--) | 刷新访问令牌 |
| [setAccessToken(String value)](#setAccessToken-java.lang.String-) | 获取或设置 OAuth 2.0 访问令牌。如果设置了刷新令牌，将自动生成访问令牌。 |
| [setDefaultTimeout(int value)](#setDefaultTimeout-int-) | 获取或设置 ActiveSync 客户端实例的默认超时时间值。默认值为 100,000 毫秒（100 秒）。 |
| [setProxy(System.Net.IWebProxy value)](#setProxy-com.aspose.ms.System.Net.IWebProxy-) | 获取或设置代理. |
| [setTimeout(int value)](#setTimeout-int-) | 获取或设置在操作超时前等待的毫秒数. |
| [toString()](#toString--) |  |
| [useJDKHTTP(boolean value)](#useJDKHTTP-boolean-) | 设置指示是否使用 JDK HTTP 的值。 |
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
### getAccessToken() {#getAccessToken--}
```
public String getAccessToken()
```


获取或设置 OAuth 2.0 访问令牌。如果设置了刷新令牌，将自动生成访问令牌。

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDefaultEmail() {#getDefaultEmail--}
```
public String getDefaultEmail()
```


获取或设置默认电子邮件地址

**Returns:**
java.lang.String
### getDefaultTimeout() {#getDefaultTimeout--}
```
public static int getDefaultTimeout()
```


获取或设置 ActiveSync 客户端实例的默认超时时间值。默认值为 100,000 毫秒（100 秒）。

**Returns:**
int
### getInstance(String accessToken, System.Net.IWebProxy proxy, String defaultEmail) {#getInstance-java.lang.String-com.aspose.ms.System.Net.IWebProxy-java.lang.String-}
```
public static IGmailClient getInstance(String accessToken, System.Net.IWebProxy proxy, String defaultEmail)
```


获取 Gmail 客户端实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| accessToken | java.lang.String | OAuth 2.0 访问令牌 |
| proxy | com.aspose.ms.System.Net.IWebProxy | Gmail 客户端的 IWebProxy |
| defaultEmail | java.lang.String | 默认电子邮件地址 |

**Returns:**
[IGmailClient](../../com.aspose.email/igmailclient) - Returns instance of Gmail client
### getInstance(String accessToken, String defaultEmail) {#getInstance-java.lang.String-java.lang.String-}
```
public static IGmailClient getInstance(String accessToken, String defaultEmail)
```


获取 Gmail 客户端实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| accessToken | java.lang.String | OAuth 2.0 访问令牌 |
| defaultEmail | java.lang.String | 默认电子邮件地址 |

**Returns:**
[IGmailClient](../../com.aspose.email/igmailclient) - Returns instance of Gmail client
### getInstance(String clientId, String clientSecret, String refreshToken, System.Net.IWebProxy proxy, String defaultEmail) {#getInstance-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.Net.IWebProxy-java.lang.String-}
```
public static IGmailClient getInstance(String clientId, String clientSecret, String refreshToken, System.Net.IWebProxy proxy, String defaultEmail)
```


获取 Gmail 客户端实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| clientId | java.lang.String | 在应用程序注册期间从 Google Cloud Console 获取的客户端 ID。 |
| clientSecret | java.lang.String | 在应用程序注册期间获取的客户端密钥。 |
| refreshToken | java.lang.String | OAuth 2.0 刷新令牌 |
| proxy | com.aspose.ms.System.Net.IWebProxy | Gmail 客户端的 IWebProxy |
| defaultEmail | java.lang.String | 默认电子邮件地址 |

**Returns:**
[IGmailClient](../../com.aspose.email/igmailclient) - Returns instance of Gmail client
### getInstance(String clientId, String clientSecret, String refreshToken, String defaultEmail) {#getInstance-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public static IGmailClient getInstance(String clientId, String clientSecret, String refreshToken, String defaultEmail)
```


获取 Gmail 客户端实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| clientId | java.lang.String | 在应用程序注册期间从 Google Cloud Console 获取的客户端 ID。 |
| clientSecret | java.lang.String | 在应用程序注册期间获取的客户端密钥。 |
| refreshToken | java.lang.String | OAuth 2.0 刷新令牌 |
| defaultEmail | java.lang.String | 默认电子邮件地址 |

**Returns:**
[IGmailClient](../../com.aspose.email/igmailclient) - Returns instance of Gmail client
### getProxy() {#getProxy--}
```
public System.Net.IWebProxy getProxy()
```


获取或设置代理.

**Returns:**
com.aspose.ms.System.Net.IWebProxy
### getTimeout() {#getTimeout--}
```
public int getTimeout()
```


获取或设置在操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。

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




### refreshToken() {#refreshToken--}
```
public void refreshToken()
```


刷新访问令牌

### setAccessToken(String value) {#setAccessToken-java.lang.String-}
```
public void setAccessToken(String value)
```


获取或设置 OAuth 2.0 访问令牌。如果设置了刷新令牌，将自动生成访问令牌。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setDefaultTimeout(int value) {#setDefaultTimeout-int-}
```
public static void setDefaultTimeout(int value)
```


获取或设置 ActiveSync 客户端实例的默认超时时间值。默认值为 100,000 毫秒（100 秒）。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setProxy(System.Net.IWebProxy value) {#setProxy-com.aspose.ms.System.Net.IWebProxy-}
```
public void setProxy(System.Net.IWebProxy value)
```


获取或设置代理.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.IWebProxy |  |

### setTimeout(int value) {#setTimeout-int-}
```
public void setTimeout(int value)
```


获取或设置在操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### useJDKHTTP(boolean value) {#useJDKHTTP-boolean-}
```
public static void useJDKHTTP(boolean value)
```


设置指示是否使用 JDK HTTP 的值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean | 如果应使用 JDK HTTP，则为 True。 |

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

