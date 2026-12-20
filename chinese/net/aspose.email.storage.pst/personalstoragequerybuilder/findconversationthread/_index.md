---
title: "PersonalStorageQueryBuilder.FindConversationThread"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorageQueryBuilder 方法。添加一个条件，以查找与指定邮件属于同一会话的邮件"
type: docs
weight: 110
url: /zh/net/aspose.email.storage.pst/personalstoragequerybuilder/findconversationthread/
---
## PersonalStorageQueryBuilder.FindConversationThread method

添加一个条件，以查找与指定邮件属于同一会话的邮件。

```csharp
public MailQuery FindConversationThread(MessageInfo relatedMessage)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| relatedMessage | MessageInfo | 会话中的一条邮件。 |

### 返回值

会话的查询，如果 *relatedMessage* 没有会话索引或主题，则为 `null`。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *relatedMessage* 为 `null`。 |

### 另请参见

* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [MessageInfo](../../messageinfo/)
* class [PersonalStorageQueryBuilder](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstoragequerybuilder/)
* assembly [Aspose.Email](../../../)


