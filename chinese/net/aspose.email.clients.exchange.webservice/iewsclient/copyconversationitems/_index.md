---
title: "IEWSClient.CopyConversationItems"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。将对话项复制到指定的目标文件夹"
type: docs
weight: 440
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/copyconversationitems/
---
## CopyConversationItems(string, string) {#copyconversationitems}

将会话项目复制到指定的目标文件夹。

```csharp
public void CopyConversationItems(string conversationId, string destinationFolderId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| conversationId | 字符串 | 要复制的对话的 Id |
| destinationFolderId | 字符串 | 要将项目复制到的文件夹的 Id |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* 为 `null` 或 `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *destinationFolderId* 为 `null` 或 `empty` |

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CopyConversationItems(string, string, string) {#copyconversationitems_1}

将位于指定文件夹中的会话项目复制到指定的目标文件夹。

```csharp
public void CopyConversationItems(string conversationId, string contextFolderId, 
    string destinationFolderId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| conversationId | 字符串 | 要复制的对话的 Id |
| contextFolderId | 字符串 | 对话项所在的文件夹的 Id。注意：如果设置为 null（或 empty），所有对话项将被复制 |
| destinationFolderId | 字符串 | 要将项目复制到的文件夹的 Id |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* 为 `null` 或 `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *destinationFolderId* 为 `null` 或 `empty` |

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


