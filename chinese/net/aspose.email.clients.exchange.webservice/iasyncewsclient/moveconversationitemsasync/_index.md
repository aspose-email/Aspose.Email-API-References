---
title: "IAsyncEwsClient.MoveConversationItemsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。将位于指定文件夹中的会话项移动到指定的目标文件夹"
type: docs
weight: 560
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/moveconversationitemsasync/
---
## IAsyncEwsClient.MoveConversationItemsAsync method

将位于指定文件夹中的会话项目移动到指定的目标文件夹。

```csharp
public Task MoveConversationItemsAsync(string conversationId, string destinationFolderId, 
    string contextFolderId = null, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| conversationId | 字符串 | 要移动的对话的 Id |
| destinationFolderId | 字符串 | 要将项目移动到的文件夹的 Id |
| contextFolderId | 字符串 | 要从中移动对话项的文件夹的 Id。注意：如果设置为 null（或 empty），所有对话项将被移动 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* 为 `null` 或 `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *destinationFolderId* 为 `null` 或 `empty` |

### 另请参见

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


