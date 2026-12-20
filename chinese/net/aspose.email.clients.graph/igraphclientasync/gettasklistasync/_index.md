---
title: "IGraphClientAsync.GetTaskListAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步按 ID 获取任务列表。"
type: docs
weight: 290
url: /zh/net/aspose.email.clients.graph/igraphclientasync/gettasklistasync/
---
## IGraphClientAsync.GetTaskListAsync method

异步按 ID 获取任务列表。

```csharp
public Task<TaskListInfo> GetTaskListAsync(string id, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 要获取的任务列表的 ID。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含获取的 [`TaskListInfo`](../../tasklistinfo/)。

### 另请参见

* class [TaskListInfo](../../tasklistinfo/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


