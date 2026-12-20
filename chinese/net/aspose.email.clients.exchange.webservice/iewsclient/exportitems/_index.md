---
title: "IEWSClient.ExportItems"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。导出邮箱中指定的项目"
type: docs
weight: 700
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/exportitems/
---
## IEWSClient.ExportItems method

从邮箱导出指定的项目

```csharp
public ExchangeStreamedItem[] ExportItems(params string[] itemIds)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemIds | String[] | 要导出的项目的 Id |

### 返回值

[`ExchangeStreamedItem`](../../exchangestreameditem/) 的数组

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *itemIds* 为 `null` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *itemIds* 为 `empty` |

### 另请参见

* class [ExchangeStreamedItem](../../exchangestreameditem/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


