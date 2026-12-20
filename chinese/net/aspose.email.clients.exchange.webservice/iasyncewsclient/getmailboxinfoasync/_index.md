---
title: "IAsyncEwsClient.GetMailboxInfoAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。获取邮箱信息"
type: docs
weight: 370
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getmailboxinfoasync/
---
## IAsyncEwsClient.GetMailboxInfoAsync method

获取邮箱信息

```csharp
public Task<ExchangeMailboxInfo> GetMailboxInfoAsync(string mailbox = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailbox | 字符串 | 要读取的邮箱。注意：如果 mailbox 设置为 `null` 或 `empty`，将使用默认邮箱 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

[`ExchangeMailboxInfo`](../../../aspose.email.clients.exchange/exchangemailboxinfo/) that represents mailbox information

### 异常

| 异常 | 条件 |
| --- | --- |
| [ExchangeException](../../../aspose.email/exchangeexception/) | 无法读取邮箱信息。 |

### 另请参见

* class [ExchangeMailboxInfo](../../../aspose.email.clients.exchange/exchangemailboxinfo/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


