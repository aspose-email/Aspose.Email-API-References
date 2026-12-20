---
title: "IGraphClientAsync.GetOneNoteOperationStatusAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步获取 OneNote 操作的状态"
type: docs
weight: 280
url: /zh/net/aspose.email.clients.graph/igraphclientasync/getonenoteoperationstatusasync/
---
## IGraphClientAsync.GetOneNoteOperationStatusAsync method

异步获取 OneNote 操作的状态。

```csharp
public Task<OnenoteOperation> GetOneNoteOperationStatusAsync(string operationId, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| operationId | 字符串 | OneNote 操作的 ID。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含 [`OnenoteOperation`](../../onenoteoperation/) 的状态。

### 另请参见

* class [OnenoteOperation](../../onenoteoperation/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


