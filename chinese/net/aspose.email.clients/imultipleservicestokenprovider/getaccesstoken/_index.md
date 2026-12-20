---
title: "IMultipleServicesTokenProvider.GetAccessToken"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IMultipleServicesTokenProvider 方法。获取 oAuth 访问令牌。如果令牌存在且未过期，则返回当前令牌；否则向服务器请求新令牌。"
type: docs
weight: 10
url: /zh/net/aspose.email.clients/imultipleservicestokenprovider/getaccesstoken/
---
## GetAccessToken(string) {#getaccesstoken_1}

获取 oAuth 访问令牌。如果令牌存在且其过期日期未过期，则返回当前令牌；否则向服务器请求新令牌。

```csharp
public OAuthToken GetAccessToken(string service)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 服务 | 字符串 | 此访问令牌适用的服务。 |

### 返回值

返回 oAuth 访问令牌

### 另请参见

* class [OAuthToken](../../oauthtoken/)
* interface [IMultipleServicesTokenProvider](../)
* namespace [Aspose.Email.Clients](../../imultipleservicestokenprovider/)
* assembly [Aspose.Email](../../../)

---

## GetAccessToken(bool, string) {#getaccesstoken}

获取 oAuth 访问令牌。

```csharp
public OAuthToken GetAccessToken(bool ignoreExistingToken, string service)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| ignoreExistingToken | 布尔 | 如果 ignoreExistingToken 为 true，则从服务器请求新令牌。否则行为取决于令牌是否存在。如果令牌存在且其过期日期未过期，则返回当前令牌，否则从服务器请求新令牌。 |
| 服务 | 字符串 | 此访问令牌适用的服务。 |

### 返回值

返回 oAuth 访问令牌

### 另请参见

* class [OAuthToken](../../oauthtoken/)
* interface [IMultipleServicesTokenProvider](../)
* namespace [Aspose.Email.Clients](../../imultipleservicestokenprovider/)
* assembly [Aspose.Email](../../../)


