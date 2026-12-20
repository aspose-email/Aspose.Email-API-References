---
title: "IAsyncEwsClient.GetContactAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。根据指定标识符检索联系人信息"
type: docs
weight: 320
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getcontactasync/
---
## IAsyncEwsClient.GetContactAsync method

根据指定标识符检索联系人信息。

```csharp
public Task<Contact> GetContactAsync(string contactId, 
    ExchangeListContactsOptions options = ExchangeListContactsOptions.FetchPhoto, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contactId | 字符串 | 联系人标识符。 |
| options | ExchangeListContactsOptions | 检索联系人的设置。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

联系人信息

### 另请参见

* class [Contact](../../../aspose.email.personalinfo/contact/)
* enum [ExchangeListContactsOptions](../../exchangelistcontactsoptions/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


