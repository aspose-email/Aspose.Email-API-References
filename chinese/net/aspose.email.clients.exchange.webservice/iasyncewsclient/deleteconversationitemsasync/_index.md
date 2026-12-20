---
title: "IAsyncEwsClient.DeleteConversationItemsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。删除位于指定文件夹中的会话项。"
type: docs
weight: 150
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/deleteconversationitemsasync/
---
## IAsyncEwsClient.DeleteConversationItemsAsync method

删除位于指定文件夹中的会话项目

```csharp
public Task DeleteConversationItemsAsync(string conversationId, string contextFolderId = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| conversationId | 字符串 | 要删除的会话 ID |
| contextFolderId | 字符串 | 要删除会话项目的文件夹 ID。注意：如果设置为 null（或为空），所有会话项目将被删除 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* 为 `null` 或 `empty` |

### 另请参见

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


