---
title: "IAsyncEwsClient.CreateItemsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。在指定文件夹中创建指定的项目"
type: docs
weight: 120
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createitemsasync/
---
## IAsyncEwsClient.CreateItemsAsync method

在指定文件夹中创建指定的项目

```csharp
public Task<IEnumerable<ExchangeUploadItemResult>> CreateItemsAsync(
    IEnumerable<ExchangeStreamedItem> items, string parentFolderUri, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 项目 | IEnumerable`1 | 要上传的项目 |
| parentFolderUri | 字符串 | 指定放置项的文件夹 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

一个 [`ExchangeUploadItemResult`](../../exchangeuploaditemresult/) 数组

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *items* 为 `null` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *items* 为 `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *parentFolderUri* 为 `null` 或 `empty` |

### 另请参见

* class [ExchangeUploadItemResult](../../exchangeuploaditemresult/)
* class [ExchangeStreamedItem](../../exchangestreameditem/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


