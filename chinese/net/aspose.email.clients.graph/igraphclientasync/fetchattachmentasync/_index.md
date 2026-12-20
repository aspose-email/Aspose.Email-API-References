---
title: "IGraphClientAsync.FetchAttachmentAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步按 ID 获取附件。"
type: docs
weight: 180
url: /zh/net/aspose.email.clients.graph/igraphclientasync/fetchattachmentasync/
---
## IGraphClientAsync.FetchAttachmentAsync method

异步按 ID 获取附件。

```csharp
public Task<MapiAttachment> FetchAttachmentAsync(string id, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 要获取的附件的 ID。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含获取的 [`MapiAttachment`](../../../aspose.email.mapi/mapiattachment/)。

### 另请参见

* class [MapiAttachment](../../../aspose.email.mapi/mapiattachment/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


