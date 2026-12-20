---
title: "IAsyncTokenProvider.GetAccessTokenAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncTokenProvider 方法。获取 oAuth 访问令牌"
type: docs
weight: 10
url: /zh/net/aspose.email.clients/iasynctokenprovider/getaccesstokenasync/
---
## IAsyncTokenProvider.GetAccessTokenAsync method

获取 oAuth 访问令牌。

```csharp
public Task<OAuthToken> GetAccessTokenAsync(bool ignoreExistingToken = false, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| ignoreExistingToken | 布尔 | 如果 ignoreExistingToken 为 true，则从服务器请求新令牌。否则行为取决于令牌是否存在。如果令牌存在且其过期日期未过期，则返回当前令牌，否则从服务器请求新令牌。 |
| 取消令牌 | CancellationToken | 取消令牌 |

### 返回值

返回 oAuth 访问令牌

### 另请参见

* class [OAuthToken](../../oauthtoken/)
* interface [IAsyncTokenProvider](../)
* namespace [Aspose.Email.Clients](../../iasynctokenprovider/)
* assembly [Aspose.Email](../../../)


