---
title: "IGraphClientAsync.UpdateTaskAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步更新任务"
type: docs
weight: 560
url: /zh/net/aspose.email.clients.graph/igraphclientasync/updatetaskasync/
---
## UpdateTaskAsync(MapiTask, CancellationToken) {#updatetaskasync_1}

异步更新任务。

```csharp
public Task<MapiTask> UpdateTaskAsync(MapiTask task, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| task | MapiTask | 要更新的 [`MapiTask`](../../../aspose.email.mapi/mapitask/)。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已更新的 [`MapiTask`](../../../aspose.email.mapi/mapitask/)。

### 另请参见

* class [MapiTask](../../../aspose.email.mapi/mapitask/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)

---

## UpdateTaskAsync(MapiTask, UpdateSettings, CancellationToken) {#updatetaskasync}

异步使用可选更新设置更新任务。

```csharp
public Task<MapiTask> UpdateTaskAsync(MapiTask task, UpdateSettings updateSettings, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| task | MapiTask | 要更新的 [`MapiTask`](../../../aspose.email.mapi/mapitask/)。 |
| updateSettings | UpdateSettings | 要使用的更新设置。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已更新的 [`MapiTask`](../../../aspose.email.mapi/mapitask/)。

### 另请参见

* class [MapiTask](../../../aspose.email.mapi/mapitask/)
* class [UpdateSettings](../../updatesettings/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


