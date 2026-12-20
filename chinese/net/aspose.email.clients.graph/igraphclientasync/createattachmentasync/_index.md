---
title: "IGraphClientAsync.CreateAttachmentAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步在指定的父项中创建附件"
type: docs
weight: 40
url: /zh/net/aspose.email.clients.graph/igraphclientasync/createattachmentasync/
---
## IGraphClientAsync.CreateAttachmentAsync method

异步在指定的父项中创建附件。

```csharp
public Task<MapiAttachment> CreateAttachmentAsync(string parentId, MapiAttachment attachment, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentId | 字符串 | 父项（消息、事件等）的 ID。 |
| attachment | MapiAttachment | 要创建的 [`MapiAttachment`](../../../aspose.email.mapi/mapiattachment/)。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已创建的 [`MapiAttachment`](../../../aspose.email.mapi/mapiattachment/)。

### 另请参见

* class [MapiAttachment](../../../aspose.email.mapi/mapiattachment/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


