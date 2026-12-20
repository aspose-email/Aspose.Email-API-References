---
title: "FollowUpManager.SetFlag"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FollowUpManager 方法。 在消息上设置跟进标记。"
type: docs
weight: 130
url: /zh/net/aspose.email.mapi/followupmanager/setflag/
---
## SetFlag(MapiMessageItemBase, string) {#setflag}

在消息上设置跟进标记。

```csharp
public static void SetFlag(MapiMessageItemBase message, string flagRequest)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MapiMessageItemBase | 要标记的消息。 |
| flagRequest | 字符串 | Outlook 在标记旁显示的请求操作，例如 `Follow up`。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | 如果 *flagRequest* 为 null 或为空。 |
| ArgumentNullException | 如果 *message* 为 null。 |

### 另请参见

* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)

---

## SetFlag(MapiMessageItemBase, string, DateTime, DateTime) {#setflag_1}

在消息上设置带有开始日期和截止日期的跟进标记。

```csharp
public static void SetFlag(MapiMessageItemBase message, string flagRequest, DateTime startDate, 
    DateTime dueDate)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MapiMessageItemBase | 要标记的消息。 |
| flagRequest | 字符串 | Outlook 在标记旁显示的请求操作，例如 `Follow up`。 |
| startDate | DateTime | 后续开始的日期。 |
| dueDate | DateTime | 后续截止的日期。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | 如果 *flagRequest* 为 null 或为空。 |
| ArgumentNullException | 如果 *message* 为 null。 |

### 另请参见

* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)


