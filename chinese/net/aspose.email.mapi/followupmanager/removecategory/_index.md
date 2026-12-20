---
title: "FollowUpManager.RemoveCategory"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FollowUpManager 方法。 从消息中移除类别。"
type: docs
weight: 110
url: /zh/net/aspose.email.mapi/followupmanager/removecategory/
---
## FollowUpManager.RemoveCategory method

从消息中移除一个类别。

```csharp
public static void RemoveCategory(MapiMessageItemBase message, string categoryName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MapiMessageItemBase | 要更改的消息。 |
| categoryName | 字符串 | 要移除的类别名称。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *message* 为 null。 |
| ArgumentException | 如果 *categoryName* 为 null 或为空。 |

### 另请参见

* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)


