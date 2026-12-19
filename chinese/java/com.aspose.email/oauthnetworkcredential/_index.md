---
title: "OAuthNetworkCredential"
second_title: "Aspose.Email for Java API 参考"
description: "表示用于 OAuth 身份验证的 NetworkCredential。"
type: docs
weight: 565
url: /zh/java/com.aspose.email/oauthnetworkcredential/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.Net.NetworkCredential

**All Implemented Interfaces:**
com.aspose.ms.System.Net.ICredentialsByHost
```
public class OAuthNetworkCredential extends System.Net.NetworkCredential implements System.Net.ICredentialsByHost
```

表示用于 OAuth 身份验证的 NetworkCredential。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [OAuthNetworkCredential(String accessToken)](#OAuthNetworkCredential-java.lang.String-) | 初始化一个新的 [OAuthNetworkCredential](../../com.aspose.email/oauthnetworkcredential) 类的实例 |
| [OAuthNetworkCredential(ITokenProvider tokenProvider)](#OAuthNetworkCredential-com.aspose.email.ITokenProvider-) | 初始化一个新的 [OAuthNetworkCredential](../../com.aspose.email/oauthnetworkcredential) 类的实例 |
| [OAuthNetworkCredential(String userName, String accessToken)](#OAuthNetworkCredential-java.lang.String-java.lang.String-) | 初始化一个新的 [OAuthNetworkCredential](../../com.aspose.email/oauthnetworkcredential) 类的实例 |
| [OAuthNetworkCredential(String userName, ITokenProvider tokenProvider)](#OAuthNetworkCredential-java.lang.String-com.aspose.email.ITokenProvider-) | 初始化一个新的 [OAuthNetworkCredential](../../com.aspose.email/oauthnetworkcredential) 类的实例 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAccessToken()](#getAccessToken--) | 获取 OAuth 2.0 访问令牌。 |
| [getClass()](#getClass--) |  |
| [getCredential(System.Uri uri, String authType)](#getCredential-com.aspose.ms.System.Uri-java.lang.String-) |  |
| [getCredential(String host, int port, String authenticationType)](#getCredential-java.lang.String-int-java.lang.String-) | \{@inheritDoc\} |
| [getDomain()](#getDomain--) |  |
| [getPassword()](#getPassword--) |  |
| [getTokenProvider()](#getTokenProvider--) | 获取令牌提供程序。 |
| [getUserName()](#getUserName--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDomain(String value)](#setDomain-java.lang.String-) |  |
| [setPassword(String value)](#setPassword-java.lang.String-) |  |
| [setUserName(String value)](#setUserName-java.lang.String-) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### OAuthNetworkCredential(String accessToken) {#OAuthNetworkCredential-java.lang.String-}
```
public OAuthNetworkCredential(String accessToken)
```


初始化一个新的 [OAuthNetworkCredential](../../com.aspose.email/oauthnetworkcredential) 类的实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| accessToken | java.lang.String | 访问令牌 |

### OAuthNetworkCredential(ITokenProvider tokenProvider) {#OAuthNetworkCredential-com.aspose.email.ITokenProvider-}
```
public OAuthNetworkCredential(ITokenProvider tokenProvider)
```


初始化一个新的 [OAuthNetworkCredential](../../com.aspose.email/oauthnetworkcredential) 类的实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tokenProvider | [ITokenProvider](../../com.aspose.email/itokenprovider) | 令牌提供程序 |

### OAuthNetworkCredential(String userName, String accessToken) {#OAuthNetworkCredential-java.lang.String-java.lang.String-}
```
public OAuthNetworkCredential(String userName, String accessToken)
```


初始化一个新的 [OAuthNetworkCredential](../../com.aspose.email/oauthnetworkcredential) 类的实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| userName | java.lang.String | 用户名 |
| accessToken | java.lang.String | 访问令牌 |

### OAuthNetworkCredential(String userName, ITokenProvider tokenProvider) {#OAuthNetworkCredential-java.lang.String-com.aspose.email.ITokenProvider-}
```
public OAuthNetworkCredential(String userName, ITokenProvider tokenProvider)
```


初始化一个新的 [OAuthNetworkCredential](../../com.aspose.email/oauthnetworkcredential) 类的实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| userName | java.lang.String | 用户名 |
| tokenProvider | [ITokenProvider](../../com.aspose.email/itokenprovider) | 令牌提供程序 |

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
public final String getAccessToken()
```


获取 OAuth 2.0 访问令牌。

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCredential(System.Uri uri, String authType) {#getCredential-com.aspose.ms.System.Uri-java.lang.String-}
```
public System.Net.NetworkCredential getCredential(System.Uri uri, String authType)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uri | com.aspose.ms.System.Uri |  |
| authType | java.lang.String |  |

**Returns:**
com.aspose.ms.System.Net.NetworkCredential
### getCredential(String host, int port, String authenticationType) {#getCredential-java.lang.String-int-java.lang.String-}
```
public final System.Net.NetworkCredential getCredential(String host, int port, String authenticationType)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String |  |
| 端口 | int |  |
| authenticationType | java.lang.String |  |

**Returns:**
com.aspose.ms.System.Net.NetworkCredential
### getDomain() {#getDomain--}
```
public String getDomain()
```




**Returns:**
java.lang.String
### getPassword() {#getPassword--}
```
public String getPassword()
```




**Returns:**
java.lang.String
### getTokenProvider() {#getTokenProvider--}
```
public final ITokenProvider getTokenProvider()
```


获取令牌提供程序。

**Returns:**
[ITokenProvider](../../com.aspose.email/itokenprovider)
### getUserName() {#getUserName--}
```
public String getUserName()
```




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




### setDomain(String value) {#setDomain-java.lang.String-}
```
public void setDomain(String value)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setPassword(String value) {#setPassword-java.lang.String-}
```
public void setPassword(String value)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setUserName(String value) {#setUserName-java.lang.String-}
```
public void setUserName(String value)
```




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

