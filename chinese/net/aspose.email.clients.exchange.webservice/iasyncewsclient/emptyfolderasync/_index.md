---
title: "IAsyncEwsClient.EmptyFolderAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。清空指定的文件夹"
type: docs
weight: 200
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/emptyfolderasync/
---
## IAsyncEwsClient.EmptyFolderAsync method

清空指定的文件夹

```csharp
public Task EmptyFolderAsync(string folderUri, 
    EmptyFolderOptions options = EmptyFolderOptions.None, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | 字符串 | 指定要清空的文件夹 |
| options | EmptyFolderOptions | 指定清空文件夹的选项 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [ExchangeException](../../../aspose.email/exchangeexception/) | 清空文件夹操作失败 |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folderUri* 为 `null` 或 `empty` |

### 另请参见

* enum [EmptyFolderOptions](../../emptyfolderoptions/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


