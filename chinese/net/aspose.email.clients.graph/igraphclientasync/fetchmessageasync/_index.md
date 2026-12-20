---
title: "IGraphClientAsync.FetchMessageAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步按 ID 获取消息。"
type: docs
weight: 220
url: /zh/net/aspose.email.clients.graph/igraphclientasync/fetchmessageasync/
---
## IGraphClientAsync.FetchMessageAsync method

异步按 ID 获取消息。

```csharp
public Task<MapiMessage> FetchMessageAsync(string id, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 要获取的消息的 ID。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已获取的 [`MapiMessage`](../../../aspose.email.mapi/mapimessage/)。

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


