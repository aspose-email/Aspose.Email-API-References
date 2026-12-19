---
title: "TokenProvider"
second_title: "Aspose.Email for Java API 参考"
description: "类 TokenProvider 允许检索邮件服务的访问令牌。"
type: docs
weight: 713
url: /zh/java/com.aspose.email/tokenprovider/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.email.ITokenProvider](../../com.aspose.email/itokenprovider)
```
public class TokenProvider implements ITokenProvider
```

类 TokenProvider 允许检索邮件服务的访问令牌。
## 方法

| 方法 | 描述 |
| --- | --- |
| [dispose()](#dispose--) | 执行释放资源。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAccessToken()](#getAccessToken--) | 获取 oAuth 访问令牌。 |
| [getAccessToken(boolean ignoreExistingToken)](#getAccessToken-boolean-) | 获取 oAuth 访问令牌。 |
| [getClass()](#getClass--) |  |
| [getClientId()](#getClientId--) | 在应用注册期间获取的客户端 ID。 |
| [getClientSecret()](#getClientSecret--) | 在应用程序注册期间获取的客户端密钥。 |
| [getExtraParameters()](#getExtraParameters--) | 获取请求的额外参数 |
| [getInstance(String requestUrl, String clientId, String clientSecret, String refreshToken)](#getInstance-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | 获取针对已定义参数的 OutlookTokenProvider 实例。 |
| [getLogin()](#getLogin--) | 获取或设置基本授权的登录名 |
| [getPassword()](#getPassword--) | 获取或设置基本授权的密码 |
| [getRefreshToken()](#getRefreshToken--) | OAuth 2.0 刷新令牌 |
| [getRequestUrl()](#getRequestUrl--) | 获取访问令牌的 URL。 |
| [getUseBasicAuthorization()](#getUseBasicAuthorization--) | 获取或设置指示是否使用基本授权的值 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setLogin(String value)](#setLogin-java.lang.String-) | 获取或设置基本授权的登录名 |
| [setPassword(String value)](#setPassword-java.lang.String-) | 获取或设置基本授权的密码 |
| [setUseBasicAuthorization(boolean value)](#setUseBasicAuthorization-boolean-) | 获取或设置指示是否使用基本授权的值 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### dispose() {#dispose--}
```
public void dispose()
```


执行释放资源。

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
public OAuthToken getAccessToken()
```


获取 oAuth 访问令牌。如果令牌存在且其过期日期未过期，则返回当前令牌；否则向服务器请求新令牌。

**Returns:**
[OAuthToken](../../com.aspose.email/oauthtoken) - Returns oAuth access token
### getAccessToken(boolean ignoreExistingToken) {#getAccessToken-boolean-}
```
public OAuthToken getAccessToken(boolean ignoreExistingToken)
```


获取 oAuth 访问令牌。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| ignoreExistingToken | boolean | 如果 ignoreExistingToken 为 true，则向服务器请求新令牌。否则行为取决于令牌是否存在。如果令牌存在且其过期日期未过期，则返回当前令牌；否则向服务器请求新令牌。 |

**Returns:**
[OAuthToken](../../com.aspose.email/oauthtoken) - Returns oAuth access token
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getClientId() {#getClientId--}
```
public String getClientId()
```


在应用注册期间获取的客户端 ID。

**Returns:**
java.lang.String
### getClientSecret() {#getClientSecret--}
```
public String getClientSecret()
```


在应用程序注册期间获取的客户端密钥。

**Returns:**
java.lang.String
### getExtraParameters() {#getExtraParameters--}
```
public System.Collections.Generic.KeyValuePair<String,String>[] getExtraParameters()
```


获取请求的额外参数

**Returns:**
com.aspose.ms.System.Collections.Generic.KeyValuePair<java.lang.String,java.lang.String>[]
### getInstance(String requestUrl, String clientId, String clientSecret, String refreshToken) {#getInstance-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public static TokenProvider getInstance(String requestUrl, String clientId, String clientSecret, String refreshToken)
```


获取针对已定义参数的 OutlookTokenProvider 实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| requestUrl | java.lang.String | 获取访问令牌的 URL。 |
| clientId | java.lang.String | 在应用程序注册期间从 Microsoft 帐户开发者中心获取的客户端 ID。 |
| clientSecret | java.lang.String | 在应用程序注册期间获取的客户端密钥。 |
| refreshToken | java.lang.String | OAuth 2.0 刷新令牌 |

**Returns:**
[TokenProvider](../../com.aspose.email/tokenprovider) - Returns an instance of the OutlookTokenProvider for defined parameters.
### getLogin() {#getLogin--}
```
public String getLogin()
```


获取或设置基本授权的登录名

**Returns:**
java.lang.String
### getPassword() {#getPassword--}
```
public String getPassword()
```


获取或设置基本授权的密码

**Returns:**
java.lang.String
### getRefreshToken() {#getRefreshToken--}
```
public String getRefreshToken()
```


OAuth 2.0 刷新令牌

**Returns:**
java.lang.String
### getRequestUrl() {#getRequestUrl--}
```
public String getRequestUrl()
```


获取访问令牌的 URL。

**Returns:**
java.lang.String
### getUseBasicAuthorization() {#getUseBasicAuthorization--}
```
public boolean getUseBasicAuthorization()
```


获取或设置指示是否使用基本授权的值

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




### setLogin(String value) {#setLogin-java.lang.String-}
```
public void setLogin(String value)
```


获取或设置基本授权的登录名

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setPassword(String value) {#setPassword-java.lang.String-}
```
public void setPassword(String value)
```


获取或设置基本授权的密码

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setUseBasicAuthorization(boolean value) {#setUseBasicAuthorization-boolean-}
```
public void setUseBasicAuthorization(boolean value)
```


获取或设置指示是否使用基本授权的值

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

