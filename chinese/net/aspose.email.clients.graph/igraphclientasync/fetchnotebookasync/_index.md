---
title: "IGraphClientAsync.FetchNotebookAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步按 ID 获取笔记本"
type: docs
weight: 230
url: /zh/net/aspose.email.clients.graph/igraphclientasync/fetchnotebookasync/
---
## IGraphClientAsync.FetchNotebookAsync method

异步按 ID 获取笔记本。

```csharp
public Task<Notebook> FetchNotebookAsync(string itemId, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemId | 字符串 | 要获取的笔记本的 ID。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已获取的 [`Notebook`](../../notebook/)。

### 另请参见

* class [Notebook](../../notebook/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


