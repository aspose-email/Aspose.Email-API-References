---
title: "IAsyncEwsClient.ListMailboxesAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。列出具有 SMTP 地址的邮箱。注意返回的联系人最大数量为 100。这是所使用的 EWS 操作的限制"
type: docs
weight: 440
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listmailboxesasync/
---
## IAsyncEwsClient.ListMailboxesAsync method

列出具有 SMTP 地址的邮箱。注意：返回的联系人最大数量为 100。这是所使用的 EWS 操作的限制。

```csharp
public Task<MapiContactCollection> ListMailboxesAsync(string filter = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 过滤器 | 字符串 | 过滤字符串 |
| 取消令牌 | CancellationToken | 取消令牌 |

### 返回值

一个表示联系人信息的 [`MapiContactCollection`](../../../aspose.email.mapi/mapicontactcollection/)

### 另请参见

* class [MapiContactCollection](../../../aspose.email.mapi/mapicontactcollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


