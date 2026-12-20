---
title: "IAsyncEwsClient.GetMailboxesAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。列出具有 SMTP 地址的邮箱。注意返回的联系人最大数量为 100。这是所使用的 EWS 操作的限制"
type: docs
weight: 360
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getmailboxesasync/
---
## IAsyncEwsClient.GetMailboxesAsync method

列出具有 SMTP 地址的邮箱。注意：返回的联系人最大数量为 100。这是所使用的 EWS 操作的限制。

```csharp
public Task<Contact[]> GetMailboxesAsync(CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 取消令牌 | CancellationToken | 取消令牌 |

### 返回值

表示联系信息的联系人

### 另请参见

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


