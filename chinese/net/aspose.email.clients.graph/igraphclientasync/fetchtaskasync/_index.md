---
title: "IGraphClientAsync.FetchTaskAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步根据其 ID 获取任务。"
type: docs
weight: 250
url: /zh/net/aspose.email.clients.graph/igraphclientasync/fetchtaskasync/
---
## IGraphClientAsync.FetchTaskAsync method

异步按 ID 获取任务。

```csharp
public Task<MapiTask> FetchTaskAsync(string id, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 要获取的任务的 ID。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含获取的[`MapiTask`](../../../aspose.email.mapi/mapitask/)。

### 另请参见

* class [MapiTask](../../../aspose.email.mapi/mapitask/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


