---
title: "IAsyncEwsClient.DeleteFoldersAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。删除文件夹"
type: docs
weight: 170
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/deletefoldersasync/
---
## IAsyncEwsClient.DeleteFoldersAsync method

删除文件夹

```csharp
public Task DeleteFoldersAsync(IEnumerable<string> folderUris, bool deletePermanently = false, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUris | IEnumerable`1 | 文件夹 URI 列表 |
| deletePermanently | 布尔 | 指示文件夹是应永久删除还是应移动到 DeletedItems 文件夹 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folderUris* 为 `null` |

### 另请参见

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


