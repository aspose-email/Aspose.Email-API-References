---
title: "IGraphClientAsync.ListTaskListsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步列出任务列表"
type: docs
weight: 420
url: /zh/net/aspose.email.clients.graph/igraphclientasync/listtasklistsasync/
---
## IGraphClientAsync.ListTaskListsAsync method

异步列出任务列表。

```csharp
public Task<TaskListInfoCollection> ListTaskListsAsync(ODataQueryBuilder queryBuilder = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| queryBuilder | ODataQueryBuilder | 用于过滤任务列表的可选 OData 查询构建器。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

一个表示异步操作的任务。任务结果包含 [`TaskListInfo`](../../tasklistinfo/) 的集合。

### 另请参见

* class [TaskListInfoCollection](../../tasklistinfocollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


