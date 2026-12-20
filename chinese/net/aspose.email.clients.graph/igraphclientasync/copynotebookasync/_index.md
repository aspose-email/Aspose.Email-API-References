---
title: "IGraphClientAsync.CopyNotebookAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步复制笔记本"
type: docs
weight: 30
url: /zh/net/aspose.email.clients.graph/igraphclientasync/copynotebookasync/
---
## IGraphClientAsync.CopyNotebookAsync method

异步复制笔记本。

```csharp
public Task<string> CopyNotebookAsync(string itemId, string groupId, string renameAs, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemId | 字符串 | 要复制的笔记本的 ID。 |
| groupId | 字符串 | 要将笔记本复制到的组 ID。 |
| renameAs | 字符串 | 复制后笔记本的新名称。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含操作 ID 或状态。

### 另请参见

* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


