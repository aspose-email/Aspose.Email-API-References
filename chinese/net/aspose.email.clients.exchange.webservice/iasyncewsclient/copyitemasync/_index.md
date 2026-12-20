---
title: "IAsyncEwsClient.CopyItemAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。将项目复制到指定文件夹"
type: docs
weight: 80
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/copyitemasync/
---
## IAsyncEwsClient.CopyItemAsync method

将项目复制到指定文件夹。

```csharp
public Task<string> CopyItemAsync(string itemUri, string destinationFolderUri, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemUri | 字符串 | 该项目 URI |
| destinationFolderUri | 字符串 | 目标文件夹 URI |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

已复制消息的 uri

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *itemUri* 为 `null` 或 `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *destinationFolderUri* 为 `null` 或 `empty` |

### 另请参见

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


