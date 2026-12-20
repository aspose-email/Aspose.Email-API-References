---
title: "IGraphClientAsync.ListAttachmentsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步列出指定项的附件"
type: docs
weight: 300
url: /zh/net/aspose.email.clients.graph/igraphclientasync/listattachmentsasync/
---
## IGraphClientAsync.ListAttachmentsAsync method

异步列出指定项目的附件。

```csharp
public Task<MapiAttachmentCollection> ListAttachmentsAsync(string id, 
    ODataQueryBuilder queryBuilder = null, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 父项（消息、事件等）的 ID。 |
| queryBuilder | ODataQueryBuilder | 用于过滤附件的可选 OData 查询构建器。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含 [`MapiAttachment`](../../../aspose.email.mapi/mapiattachment/) 的集合。

### 另请参见

* class [MapiAttachmentCollection](../../../aspose.email.mapi/mapiattachmentcollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


