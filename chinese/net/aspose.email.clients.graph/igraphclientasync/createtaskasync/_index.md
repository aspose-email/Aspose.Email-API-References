---
title: "IGraphClientAsync.CreateTaskAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步在指定的任务列表中创建任务。"
type: docs
weight: 130
url: /zh/net/aspose.email.clients.graph/igraphclientasync/createtaskasync/
---
## IGraphClientAsync.CreateTaskAsync method

异步在指定任务列表中创建任务。

```csharp
public Task<MapiTask> CreateTaskAsync(MapiTask task, string taskListUri, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| task | MapiTask | 要创建的 [`MapiTask`](../../../aspose.email.mapi/mapitask/)。 |
| taskListUri | 字符串 | 任务列表的 URI。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已创建的 [`MapiTask`](../../../aspose.email.mapi/mapitask/)。

### 另请参见

* class [MapiTask](../../../aspose.email.mapi/mapitask/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


