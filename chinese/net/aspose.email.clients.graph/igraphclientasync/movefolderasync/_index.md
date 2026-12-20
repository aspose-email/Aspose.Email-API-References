---
title: "IGraphClientAsync.MoveFolderAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步将邮件文件夹及其内容移动到另一个邮件文件夹。"
type: docs
weight: 440
url: /zh/net/aspose.email.clients.graph/igraphclientasync/movefolderasync/
---
## IGraphClientAsync.MoveFolderAsync method

异步将邮件文件夹及其内容移动到另一个邮件文件夹。

```csharp
public Task<FolderInfo> MoveFolderAsync(string newParentId, string itemId, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| newParentId | 字符串 | 新父文件夹的 ID。 |
| itemId | 字符串 | 要移动的项目 ID。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已移动的文件夹。

### 另请参见

* class [FolderInfo](../../folderinfo/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


