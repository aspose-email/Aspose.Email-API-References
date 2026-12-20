---
title: "FollowUpManager.SetOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FollowUpManager method. Sets the followup flag reminder categories and voting buttons of the message in one call"
type: docs
weight: 150
url: /zh/net/aspose.email.mapi/followupmanager/setoptions/
---
## FollowUpManager.SetOptions method

一次调用设置消息的跟进标记、提醒、类别和投票按钮。

```csharp
public static void SetOptions(MapiMessageItemBase message, FollowUpOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MapiMessageItemBase | 要更改的消息。 |
| options | FollowUpOptions | The settings to apply. |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *message* 为 `null`。 |
| ArgumentNullException | *options* is `null`. |

### 另请参见

* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpOptions](../../followupoptions/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)


