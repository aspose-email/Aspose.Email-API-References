---
title: "IGraphClientAsync.ListTasksAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步列出指定任务列表中的任务"
type: docs
weight: 430
url: /zh/net/aspose.email.clients.graph/igraphclientasync/listtasksasync/
---
## IGraphClientAsync.ListTasksAsync method

异步列出指定任务列表中的任务。

```csharp
public Task<MapiTaskCollection> ListTasksAsync(string id, ODataQueryBuilder queryBuilder = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 任务列表的 ID。 |
| queryBuilder | ODataQueryBuilder | 用于过滤任务的可选 OData 查询生成器。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含 [`MapiTask`](../../../aspose.email.mapi/mapitask/) 的集合。

### 另请参见

* class [MapiTaskCollection](../../../aspose.email.mapi/mapitaskcollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


