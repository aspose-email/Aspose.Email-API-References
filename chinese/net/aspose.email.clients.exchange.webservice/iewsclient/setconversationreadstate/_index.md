---
title: "IEWSClient.SetConversationReadState"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。将会话项的已读状态设置为指定的值"
type: docs
weight: 1410
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/setconversationreadstate/
---
## SetConversationReadState(string, bool) {#setconversationreadstate}

将会话项的已读状态设置为指定值

```csharp
public void SetConversationReadState(string conversationId, bool isRead)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| conversationId | 字符串 | 要更改的会话 Id |
| isRead | 布尔 | 一个启用设置会话中项目已读状态的标志。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* 为 `null` 或 `empty` |

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## SetConversationReadState(string, string, bool) {#setconversationreadstate_1}

将位于指定文件夹中的会话项的已读状态设置为指定值

```csharp
public void SetConversationReadState(string conversationId, string contextFolderId, bool isRead)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| conversationId | 字符串 | 要更改的会话 Id |
| contextFolderId | 字符串 | 对话项所在的文件夹的 Id。注意：如果设置为 null（或 empty），所有对话项将被复制 |
| isRead | 布尔 | 一个启用设置会话中项目已读状态的标志。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* 为 `null` 或 `empty` |

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


