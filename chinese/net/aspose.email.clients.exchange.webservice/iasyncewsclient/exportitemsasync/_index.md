---
title: "IAsyncEwsClient.ExportItemsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。导出邮箱中指定的项目"
type: docs
weight: 210
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/exportitemsasync/
---
## IAsyncEwsClient.ExportItemsAsync method

从邮箱导出指定的项目

```csharp
public Task<IEnumerable<ExchangeStreamedItem>> ExportItemsAsync(IEnumerable<string> itemIds, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemIds | IEnumerable`1 | 要导出的项目 ID |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

[`ExchangeStreamedItem`](../../exchangestreameditem/) 的数组

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *itemIds* 为 `null` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *itemIds* 为 `empty` |

### 另请参见

* class [ExchangeStreamedItem](../../exchangestreameditem/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


