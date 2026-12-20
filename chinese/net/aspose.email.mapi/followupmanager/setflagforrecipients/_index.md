---
title: "FollowUpManager.SetFlagForRecipients"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FollowUpManager method. Sets a flag on a draft message that reminds its recipients to follow up"
type: docs
weight: 140
url: /zh/net/aspose.email.mapi/followupmanager/setflagforrecipients/
---
## SetFlagForRecipients(MapiMessageItemBase, string) {#setflagforrecipients}

在草稿消息上设置标记，提醒收件人进行跟进。

```csharp
public static void SetFlagForRecipients(MapiMessageItemBase message, string flagRequest)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MapiMessageItemBase | The draft message to flag. |
| flagRequest | 字符串 | The requested action that recipients see with the flag. |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *message* 为 `null`。 |
| ArgumentException | *flagRequest* is `null` or empty. |
| InvalidOperationException | The message is not a draft (it has already been sent). |

### 另请参见

* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)

---

## SetFlagForRecipients(MapiMessageItemBase, string, DateTime) {#setflagforrecipients_1}

在草稿消息上设置带有提醒的标记，提醒收件人进行跟进。

```csharp
public static void SetFlagForRecipients(MapiMessageItemBase message, string flagRequest, 
    DateTime reminderTime)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MapiMessageItemBase | The draft message to flag. |
| flagRequest | 字符串 | The requested action that recipients see with the flag. |
| reminderTime | DateTime | The date and time the recipients are reminded. |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *message* 为 `null`。 |
| ArgumentException | *flagRequest* is `null` or empty. |
| InvalidOperationException | The message is not a draft (it has already been sent). |

### 另请参见

* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)


