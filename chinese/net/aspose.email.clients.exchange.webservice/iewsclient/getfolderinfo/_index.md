---
title: "IEWSClient.GetFolderInfo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。获取文件夹信息"
type: docs
weight: 930
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/getfolderinfo/
---
## IEWSClient.GetFolderInfo method

获取文件夹信息

```csharp
public ExchangeFolderInfo GetFolderInfo(string folder)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 文件夹 uri 或特殊文件夹名称 |

### 返回值

一个表示文件夹信息的 [`ExchangeFolderInfo`](../../../aspose.email.clients.exchange/exchangefolderinfo/)

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folder* 为 `null` 或 `empty` |
| [ExchangeException](../../../aspose.email/exchangeexception/) | 服务器返回错误信息 |

### 另请参见

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


