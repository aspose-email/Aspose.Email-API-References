---
title: "FollowUpManager.RemoveVotingButton"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FollowUpManager method. Removes a voting button from the message"
type: docs
weight: 120
url: /zh/net/aspose.email.mapi/followupmanager/removevotingbutton/
---
## FollowUpManager.RemoveVotingButton method

从消息中移除投票按钮。

```csharp
public static void RemoveVotingButton(MapiMessageItemBase message, string displayName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MapiMessageItemBase | 要更改的消息。 |
| displayName | 字符串 | The text of the button to remove. |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *message* 为 null。 |
| ArgumentException | If *displayName* is null or empty. |

### 另请参见

* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)


