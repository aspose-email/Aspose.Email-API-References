---
title: "IEWSClient.CreateItems"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。在指定的文件夹中创建指定的项"
type: docs
weight: 530
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/createitems/
---
## IEWSClient.CreateItems method

在指定文件夹中创建指定的项目。

```csharp
public ExchangeUploadItemResult[] CreateItems(ExchangeStreamedItem[] items, string parentFolderUri)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 项目 | ExchangeStreamedItem[] | 要上传的项 |
| parentFolderUri | 字符串 | 指定放置项的文件夹 |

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
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


