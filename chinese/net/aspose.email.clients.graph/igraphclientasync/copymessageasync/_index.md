---
title: "IGraphClientAsync.CopyMessageAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步将消息复制到新的父文件夹"
type: docs
weight: 20
url: /zh/net/aspose.email.clients.graph/igraphclientasync/copymessageasync/
---
## IGraphClientAsync.CopyMessageAsync method

异步将邮件复制到新的父文件夹。

```csharp
public Task<MapiMessage> CopyMessageAsync(string newParentId, string itemId, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| newParentId | 字符串 | 新父文件夹的 ID。 |
| itemId | 字符串 | 要复制的消息的 ID。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

一个表示异步操作的任务。任务结果包含已复制的 [`MapiMessage`](../../../aspose.email.mapi/mapimessage/)。

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


