---
title: "IAsyncEwsClient.ResolveContactsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。解析模糊的电子邮件地址和显示名称。注意，返回的联系人最大数量为 100。这是所使用的 EWS 操作的限制"
type: docs
weight: 580
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/resolvecontactsasync/
---
## IAsyncEwsClient.ResolveContactsAsync method

解析模糊的电子邮件地址和显示名称。注意：返回的联系人最大数量为 100。这是所使用的 EWS 操作的限制。

```csharp
public Task<Contact[]> ResolveContactsAsync(string unresolvedEntry, 
    ExchangeListContactsOptions options = ExchangeListContactsOptions.None, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| unresolvedEntry | 字符串 | 要解析的联系人的名称 |
| options | ExchangeListContactsOptions | 枚举联系人列表选项 |
| 取消令牌 | CancellationToken | 取消令牌 |

### 返回值

表示联系信息的联系人

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *unresolvedEntry* 为 `null` 或 `empty` |

### 另请参见

* class [Contact](../../../aspose.email.personalinfo/contact/)
* enum [ExchangeListContactsOptions](../../exchangelistcontactsoptions/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


