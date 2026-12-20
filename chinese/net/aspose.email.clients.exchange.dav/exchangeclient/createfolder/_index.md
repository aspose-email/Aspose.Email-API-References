---
title: "ExchangeClient.CreateFolder"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ExchangeClient 方法。在指定的父文件夹中创建具有指定名称的新文件夹"
type: docs
weight: 120
url: /zh/net/aspose.email.clients.exchange.dav/exchangeclient/createfolder/
---
## ExchangeClient.CreateFolder method

在指定的父文件夹中创建具有指定名称的新文件夹。

```csharp
public void CreateFolder(string parentFolderUri, string name)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | 字符串 | 父文件夹的 URI。 |
| 名称 | 字符串 | 要创建的文件夹名称。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *parentFolderUri* 或 *name* 为 `null` 或 `empty`。 |

### 另请参见

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


