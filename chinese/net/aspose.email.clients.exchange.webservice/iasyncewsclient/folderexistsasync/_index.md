---
title: "IAsyncEwsClient.FolderExistsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。检查指定的文件夹是否存在"
type: docs
weight: 310
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/folderexistsasync/
---
## IAsyncEwsClient.FolderExistsAsync method

检查指定的文件夹是否存在。

```csharp
public Task<bool> FolderExistsAsync(string parentFolderUri, string folderName, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | 字符串 | 父文件夹的 URI。 |
| folderName | 字符串 | 文件夹名称。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

`true` 如果指定的文件夹在指定的父文件夹中存在；否则为 `false`。

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *parentFolderUri* 或 *folderName* 为 `null` 或 `empty` |

### 另请参见

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


