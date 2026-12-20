---
title: "FollowUpManager.AddVotingButton"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FollowUpManager 方法。 向消息添加投票按钮。"
type: docs
weight: 20
url: /zh/net/aspose.email.mapi/followupmanager/addvotingbutton/
---
## FollowUpManager.AddVotingButton method

向消息添加投票按钮。

```csharp
public static void AddVotingButton(MapiMessageItemBase message, string displayName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MapiMessageItemBase | 要向其添加按钮的消息。 |
| displayName | 字符串 | 按钮的文本，例如 `Yes`。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *message* 为 `null`。 |
| ArgumentException | *displayName* 为 `null` 或为空。 |

### 另请参见

* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)


