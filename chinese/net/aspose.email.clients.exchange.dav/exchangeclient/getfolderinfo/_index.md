---
title: "ExchangeClient.GetFolderInfo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ExchangeClient 方法。获取文件夹信息。"
type: docs
weight: 210
url: /zh/net/aspose.email.clients.exchange.dav/exchangeclient/getfolderinfo/
---
## ExchangeClient.GetFolderInfo method

获取文件夹信息。

```csharp
public ExchangeFolderInfo GetFolderInfo(string folderUri)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | 字符串 | 文件夹 URI。 |

### 返回值

一个 [`ExchangeFolderInfo`](../../../aspose.email.clients.exchange/exchangefolderinfo/)，表示文件夹信息。

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folderUri* 为 `null` 或 `empty`。 |
| [ExchangeException](../../../aspose.email/exchangeexception/) | 服务器返回错误信息。 |

### 另请参见

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


