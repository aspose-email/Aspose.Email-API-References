---
title: "IAsyncEwsClient.UpdateItemsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。将指定的项目更新到邮箱中"
type: docs
weight: 690
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/updateitemsasync/
---
## IAsyncEwsClient.UpdateItemsAsync method

将指定的项目更新到邮箱中。

```csharp
public Task<IEnumerable<ExchangeUploadItemResult>> UpdateItemsAsync(
    IEnumerable<ExchangeStreamedItem> items, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 项目 | IEnumerable`1 | 要更新的项目。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

一个 [`ExchangeUploadItemResult`](../../exchangeuploaditemresult/) 数组

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *items* 为 `null` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *items* 为 `empty` |

### 另请参见

* class [ExchangeUploadItemResult](../../exchangeuploaditemresult/)
* class [ExchangeStreamedItem](../../exchangestreameditem/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


