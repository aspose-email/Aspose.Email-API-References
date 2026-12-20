---
title: "FollowUpManager.AddCategory"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FollowUpManager 方法。 向消息添加类别。"
type: docs
weight: 10
url: /zh/net/aspose.email.mapi/followupmanager/addcategory/
---
## FollowUpManager.AddCategory method

向消息添加类别。

```csharp
public static void AddCategory(MapiMessageItemBase message, string categoryName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MapiMessageItemBase | The message to categorize. |
| categoryName | 字符串 | 类别的名称。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *message* 为 `null`。 |
| ArgumentException | *categoryName* is `null` or empty. |

### 另请参见

* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)


