---
title: "IAsyncEwsClient.ResolveMapiContactsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。解析模糊的电子邮件地址和显示名称。注意，返回的联系人最大数量为 100。这是所使用的 EWS 操作的限制"
type: docs
weight: 590
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/resolvemapicontactsasync/
---
## IAsyncEwsClient.ResolveMapiContactsAsync method

解析模糊的电子邮件地址和显示名称。注意：返回的联系人最大数量为 100。这是所使用的 EWS 操作的限制。

```csharp
public Task<MapiContactCollection> ResolveMapiContactsAsync(string unresolvedEntry, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| unresolvedEntry | 字符串 | 要解析的联系人的名称 |
| 取消令牌 | CancellationToken | 取消令牌 |

### 返回值

一个表示联系人信息的 [`MapiContactCollection`](../../../aspose.email.mapi/mapicontactcollection/)

### 另请参见

* class [MapiContactCollection](../../../aspose.email.mapi/mapicontactcollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


