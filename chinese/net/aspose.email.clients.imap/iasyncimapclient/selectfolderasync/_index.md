---
title: "IAsyncImapClient.SelectFolderAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。选择指定的文件夹"
type: docs
weight: 340
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/selectfolderasync/
---
## IAsyncImapClient.SelectFolderAsync method

选择指定的文件夹

```csharp
public Task SelectFolderAsync(string folderName, bool? readOnly = false, 
    IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | 字符串 | 与服务器的连接 |
| folderName | Nullable`1 | 要选择的文件夹 |
| readOnly | IConnection | 指定文件夹是否以只读方式选择 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


