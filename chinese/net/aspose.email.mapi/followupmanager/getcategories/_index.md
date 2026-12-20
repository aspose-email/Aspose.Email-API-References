---
title: "FollowUpManager.GetCategories"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FollowUpManager 方法。 获取消息的类别。"
type: docs
weight: 60
url: /zh/net/aspose.email.mapi/followupmanager/getcategories/
---
## FollowUpManager.GetCategories method

获取消息的类别。

```csharp
public static IList<string> GetCategories(MapiMessageItemBase message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MapiMessageItemBase | 要读取的消息。 |

### 返回值

类别的名称；如果消息没有类别，则为空列表。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *message* 为 null。 |

### 另请参见

* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)


