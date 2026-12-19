---
title: "IMultipleServicesTokenProvider"
second_title: "Aspose.Email for Java API 参考"
description: "定义允许检索访问令牌的接口。"
type: docs
weight: 789
url: /zh/java/com.aspose.email/imultipleservicestokenprovider/
---

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public interface IMultipleServicesTokenProvider extends System.IDisposable
```

定义允许检索访问令牌的接口。
## 方法

| 方法 | 描述 |
| --- | --- |
| [getAccessToken(boolean ignoreExistingToken, String service)](#getAccessToken-boolean-java.lang.String-) | 获取 oAuth 访问令牌。 |
| [getAccessToken(String service)](#getAccessToken-java.lang.String-) | 获取 oAuth 访问令牌。 |
### getAccessToken(boolean ignoreExistingToken, String service) {#getAccessToken-boolean-java.lang.String-}
```
public abstract OAuthToken getAccessToken(boolean ignoreExistingToken, String service)
```


获取 oAuth 访问令牌。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| ignoreExistingToken | boolean | 如果 ignoreExistingToken 为 true，则向服务器请求新令牌。否则行为取决于令牌是否存在。如果令牌存在且其过期日期未过期，则返回当前令牌；否则向服务器请求新令牌。 |
| 服务 | java.lang.String | 此访问令牌适用的服务。 |

**Returns:**
[OAuthToken](../../com.aspose.email/oauthtoken) - Returns oAuth access token
### getAccessToken(String service) {#getAccessToken-java.lang.String-}
```
public abstract OAuthToken getAccessToken(String service)
```


获取 oAuth 访问令牌。如果令牌存在且其过期日期未过期，则返回当前令牌；否则向服务器请求新令牌。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 服务 | java.lang.String | 此访问令牌适用的服务。 |

**Returns:**
[OAuthToken](../../com.aspose.email/oauthtoken) - Returns oAuth access token
