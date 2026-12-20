---
title: "IEWSClient.DeleteConversationItems"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。删除指定会话的所有项目"
type: docs
weight: 580
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/deleteconversationitems/
---
## DeleteConversationItems(string) {#deleteconversationitems}

删除指定会话的所有项目

```csharp
public void DeleteConversationItems(string conversationId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| conversationId | 字符串 | 要删除的会话 ID |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* 为 `null` 或 `empty` |

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteConversationItems(string, string) {#deleteconversationitems_1}

删除位于指定文件夹中的会话项目

```csharp
public void DeleteConversationItems(string conversationId, string contextFolderId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| conversationId | 字符串 | 要删除的会话 ID |
| contextFolderId | 字符串 | 要删除会话项目的文件夹 ID。注意：如果设置为 null（或为空），所有会话项目将被删除 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* 为 `null` 或 `empty` |

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


