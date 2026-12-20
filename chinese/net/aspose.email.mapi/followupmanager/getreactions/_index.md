---
title: "FollowUpManager.GetReactions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FollowUpManager 方法。获取用户在消息上留下的诸如点赞等反应。"
type: docs
weight: 80
url: /zh/net/aspose.email.mapi/followupmanager/getreactions/
---
## FollowUpManager.GetReactions method

获取用户在消息上留下的反应（如赞、爱心等）。

```csharp
public static IList<UserReaction> GetReactions(MapiMessageItemBase message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MapiMessageItemBase | 要读取的消息。 |

### 返回值

消息的反应；如果没有则为空列表。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *message* 为 null。 |

### 另请参见

* class [UserReaction](../../userreaction/)
* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)


