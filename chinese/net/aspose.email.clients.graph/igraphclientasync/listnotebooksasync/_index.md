---
title: "IGraphClientAsync.ListNotebooksAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步列出笔记本"
type: docs
weight: 380
url: /zh/net/aspose.email.clients.graph/igraphclientasync/listnotebooksasync/
---
## IGraphClientAsync.ListNotebooksAsync method

异步列出笔记本。

```csharp
public Task<NotebookCollection> ListNotebooksAsync(ODataQueryBuilder queryBuilder = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| queryBuilder | ODataQueryBuilder | 用于过滤笔记本的可选 OData 查询生成器。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含 [`Notebook`](../../notebook/) 的集合。

### 另请参见

* class [NotebookCollection](../../notebookcollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


