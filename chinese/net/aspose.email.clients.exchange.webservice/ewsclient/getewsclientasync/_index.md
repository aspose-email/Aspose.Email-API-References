---
title: "EWSClient.GetEwsClientAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "EWSClient 方法。初始化基于 EWSClient 的新实例"
type: docs
weight: 20
url: /zh/net/aspose.email.clients.exchange.webservice/ewsclient/getewsclientasync/
---
## EWSClient.GetEwsClientAsync method

初始化基于 [`EWSClient`](../) 的新实例

```csharp
public static Task<IAsyncEwsClient> GetEwsClientAsync(string mailboxUri, ICredentials credentials, 
    WebProxy proxy = null, CancellationToken cancellationToken = default, 
    Dictionary<string, string> headers = null)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUri | 字符串 | 邮箱的 URI |
| 凭据 | ICredentials | 包含用于身份验证的凭据。 |
| proxy | WebProxy | 包含 HTTP 代理设置 |
| 取消令牌 | CancellationToken | 取消令牌 |
| headers | Dictionary`2 | 客户端的附加标头。 |

### 返回值

基于 [`EWSClient`](../) 类的实例。

### 另请参见

* interface [IAsyncEwsClient](../../iasyncewsclient/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)


