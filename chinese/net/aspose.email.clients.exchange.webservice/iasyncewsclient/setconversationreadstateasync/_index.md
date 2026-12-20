---
title: "IAsyncEwsClient.SetConversationReadStateAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。将位于指定文件夹中的会话项目的已读状态设置为指定的值"
type: docs
weight: 620
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/setconversationreadstateasync/
---
## IAsyncEwsClient.SetConversationReadStateAsync method

将位于指定文件夹中的会话项的已读状态设置为指定值

```csharp
public Task SetConversationReadStateAsync(string conversationId, bool isRead = true, 
    string contextFolderId = null, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| conversationId | 字符串 | 要更改的会话 Id |
| isRead | 布尔 | 一个启用设置会话中项目已读状态的标志。 |
| contextFolderId | 字符串 | 对话项所在的文件夹的 Id。注意：如果设置为 null（或 empty），所有对话项将被复制 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* 为 `null` 或 `empty` |

### 另请参见

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


