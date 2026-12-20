---
title: "IGraphClientAsync.ListRecentNotebooksAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步列出最近的笔记本"
type: docs
weight: 400
url: /zh/net/aspose.email.clients.graph/igraphclientasync/listrecentnotebooksasync/
---
## IGraphClientAsync.ListRecentNotebooksAsync method

异步列出最近的笔记本。

```csharp
public Task<NotebookCollection> ListRecentNotebooksAsync(bool includePersonalNotebooks, 
    ODataQueryBuilder queryBuilder = null, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| includePersonalNotebooks | 布尔 | 是否在结果中包含个人笔记本。 |
| queryBuilder | ODataQueryBuilder | 用于过滤笔记本的可选 OData 查询生成器。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含最近的 [`Notebook`](../../notebook/) 集合。

### 另请参见

* class [NotebookCollection](../../notebookcollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


