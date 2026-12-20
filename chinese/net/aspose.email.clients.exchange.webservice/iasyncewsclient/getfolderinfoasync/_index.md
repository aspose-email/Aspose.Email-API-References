---
title: "IAsyncEwsClient.GetFolderInfoAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。获取文件夹信息"
type: docs
weight: 340
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getfolderinfoasync/
---
## IAsyncEwsClient.GetFolderInfoAsync method

获取文件夹信息

```csharp
public Task<ExchangeFolderInfo> GetFolderInfoAsync(string folder, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 文件夹 URI、特殊文件夹名称。如果设置了 UseSlashAsFolderSeparator，则可以使用 path/to/folder |
| 取消令牌 | CancellationToken | 取消令牌 |

### 返回值

一个表示文件夹信息的 [`ExchangeFolderInfo`](../../../aspose.email.clients.exchange/exchangefolderinfo/)

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folder* 为 `null` 或 `empty` |
| [ExchangeException](../../../aspose.email/exchangeexception/) | 服务器返回错误信息 |

### 另请参见

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


