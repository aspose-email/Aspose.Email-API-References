---
title: "IEWSClient.UpdateItems"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。将指定的项目更新到邮箱中"
type: docs
weight: 1490
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/updateitems/
---
## IEWSClient.UpdateItems method

将指定的项目更新到邮箱中

```csharp
public ExchangeUploadItemResult[] UpdateItems(ExchangeStreamedItem[] items, string parentFolderUri)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 项目 | ExchangeStreamedItem[] | 要更新的项目 |
| parentFolderUri | 字符串 | 指定包含要更新项目的文件夹 |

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


