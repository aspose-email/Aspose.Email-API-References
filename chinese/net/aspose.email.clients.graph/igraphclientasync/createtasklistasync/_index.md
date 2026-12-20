---
title: "IGraphClientAsync.CreateTaskListAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步创建任务列表"
type: docs
weight: 140
url: /zh/net/aspose.email.clients.graph/igraphclientasync/createtasklistasync/
---
## IGraphClientAsync.CreateTaskListAsync method

异步创建任务列表。

```csharp
public Task<TaskListInfo> CreateTaskListAsync(TaskListInfo taskList, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| taskList | TaskListInfo | 要创建的 [`TaskListInfo`](../../tasklistinfo/)。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

一个表示异步操作的任务。任务结果包含已创建的 [`TaskListInfo`](../../tasklistinfo/)。

### 另请参见

* class [TaskListInfo](../../tasklistinfo/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


