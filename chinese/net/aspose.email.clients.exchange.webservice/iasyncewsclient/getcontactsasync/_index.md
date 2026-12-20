---
title: "IAsyncEwsClient.GetContactsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。列出位于服务器上指定文件夹中的联系人"
type: docs
weight: 330
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getcontactsasync/
---
## IAsyncEwsClient.GetContactsAsync method

列出服务器上指定文件夹中的联系人

```csharp
public Task<Contact[]> GetContactsAsync(string folder, 
    ExchangeListContactsOptions options = ExchangeListContactsOptions.FetchPhoto, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 用于搜索联系人的文件夹 |
| options | ExchangeListContactsOptions | 枚举联系人列表选项 |
| 取消令牌 | CancellationToken | 取消令牌 |

### 返回值

一个已读取的 [`Contact`](../../../aspose.email.personalinfo/contact/) 数组，表示联系人信息。

### 另请参见

* class [Contact](../../../aspose.email.personalinfo/contact/)
* enum [ExchangeListContactsOptions](../../exchangelistcontactsoptions/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


