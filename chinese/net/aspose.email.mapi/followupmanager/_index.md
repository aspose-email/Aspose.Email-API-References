---
title: "类 FollowUpManager"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.FollowUpManager 类。管理消息的 Outlook 跟进标记、提醒、类别和投票按钮"
type: docs
weight: 16710
url: /zh/net/aspose.email.mapi/followupmanager/
---
## FollowUpManager class

管理 Outlook 消息的跟进标记、提醒、类别和投票按钮。

```csharp
public static class FollowUpManager
```

## 方法

| 名称 | 描述 |
| --- | --- |
| static [AddCategory](../../aspose.email.mapi/followupmanager/addcategory/)(MapiMessageItemBase, string) | 向消息添加类别。 |
| static [AddVotingButton](../../aspose.email.mapi/followupmanager/addvotingbutton/)(MapiMessageItemBase, string) | 向消息添加投票按钮。 |
| static [ClearCategories](../../aspose.email.mapi/followupmanager/clearcategories/)(MapiMessageItemBase) | 从消息中移除所有类别。 |
| static [ClearFlag](../../aspose.email.mapi/followupmanager/clearflag/)(MapiMessageItemBase) | 从消息中移除跟进标记和提醒。 |
| static [ClearVotingButtons](../../aspose.email.mapi/followupmanager/clearvotingbuttons/)(MapiMessageItemBase) | 从消息中移除所有投票按钮。 |
| static [GetCategories](../../aspose.email.mapi/followupmanager/getcategories/)(MapiMessageItemBase) | 获取消息的类别。 |
| static [GetOptions](../../aspose.email.mapi/followupmanager/getoptions/)(MapiMessageItemBase) | 获取消息的跟进标记、提醒、类别和投票按钮。 |
| static [GetReactions](../../aspose.email.mapi/followupmanager/getreactions/)(MapiMessageItemBase) | 获取用户在消息上留下的反应（如赞、爱心等）。 |
| static [GetVotingButtons](../../aspose.email.mapi/followupmanager/getvotingbuttons/)(MapiMessageItemBase) | 获取消息的投票按钮。 |
| static [MarkAsCompleted](../../aspose.email.mapi/followupmanager/markascompleted/)(MapiMessageItemBase) | 将消息的跟进标记标记为已完成。 |
| static [RemoveCategory](../../aspose.email.mapi/followupmanager/removecategory/)(MapiMessageItemBase, string) | 从消息中移除一个类别。 |
| static [RemoveVotingButton](../../aspose.email.mapi/followupmanager/removevotingbutton/)(MapiMessageItemBase, string) | 从消息中移除投票按钮。 |
| static [SetFlag](../../aspose.email.mapi/followupmanager/setflag/#setflag)(MapiMessageItemBase, string) | 在消息上设置跟进标记。 |
| static [SetFlag](../../aspose.email.mapi/followupmanager/setflag/#setflag_1)(MapiMessageItemBase, string, DateTime, DateTime) | 在消息上设置带有开始日期和截止日期的跟进标记。 |
| static [SetFlagForRecipients](../../aspose.email.mapi/followupmanager/setflagforrecipients/#setflagforrecipients)(MapiMessageItemBase, string) | 在草稿消息上设置标记，提醒收件人进行跟进。 |
| static [SetFlagForRecipients](../../aspose.email.mapi/followupmanager/setflagforrecipients/#setflagforrecipients_1)(MapiMessageItemBase, string, DateTime) | 在草稿消息上设置带有提醒的标记，提醒收件人进行跟进。 |
| static [SetOptions](../../aspose.email.mapi/followupmanager/setoptions/)(MapiMessageItemBase, FollowUpOptions) | 一次调用设置消息的跟进标记、提醒、类别和投票按钮。 |

## 备注

这些方法适用于任何 [`MapiMessageItemBase`](../mapimessageitembase/) —— 如 [`MapiMessage`](../mapimessage/)、[`MapiContact`](../mapicontact/)、[`MapiTask`](../mapitask/) 等，并写入 Outlook 使用的相同 MAPI 属性，因此结果在 Outlook 中显示时就像是已在 Outlook 中设置的一样。

* follow-up flags: [`SetFlag`](./setflag/), [`SetFlagForRecipients`](./setflagforrecipients/), [`MarkAsCompleted`](./markascompleted/), [`ClearFlag`](./clearflag/); * several settings at once: [`SetOptions`](./setoptions/) and [`GetOptions`](./getoptions/) with [`FollowUpOptions`](../followupoptions/); * categories: [`AddCategory`](./addcategory/), [`RemoveCategory`](./removecategory/), [`GetCategories`](./getcategories/), [`ClearCategories`](./clearcategories/); * voting buttons: [`AddVotingButton`](./addvotingbutton/), [`RemoveVotingButton`](./removevotingbutton/), [`GetVotingButtons`](./getvotingbuttons/), [`ClearVotingButtons`](./clearvotingbuttons/); * reactions: [`GetReactions`](./getreactions/).

## 示例

下面的示例展示了如何使用 FollowUpManager 向 MAPI 消息添加跟进标记和类别。

[C#]

```csharp
// 从 MailMessage 创建 MapiMessage
MailMessage mailMessage = MailMessage.Load("message.eml");
MapiMessage mapiMessage = MapiMessage.FromMailMessage(mailMessage);

// 设置跟进标记
FollowUpManager.SetFlag(mapiMessage, "This is a follow-up message");

// 设置类别
FollowUpManager.SetCategory(mapiMessage, "Important");
FollowUpManager.SetCategory(mapiMessage, "Work");

// 标记为已完成
FollowUpManager.MarkAsComplete(mapiMessage);

// 保存带有跟进信息的消息
mapiMessage.Save("message_with_flag.msg", SaveOptions.DefaultMsgUnicode);
```

[Visual Basic]

```csharp
' Create a MapiMessage from MailMessage
Dim mailMessage As MailMessage = MailMessage.Load("message.eml")
Dim mapiMessage As MapiMessage = MapiMessage.FromMailMessage(mailMessage)

' Set a follow-up flag
FollowUpManager.SetFlag(mapiMessage, "This is a follow-up message")

' Set categories
FollowUpManager.SetCategory(mapiMessage, "Important")
FollowUpManager.SetCategory(mapiMessage, "Work")

' Mark as complete
FollowUpManager.MarkAsComplete(mapiMessage)

' Save the message with follow-up information
mapiMessage.Save("message_with_flag.msg", SaveOptions.DefaultMsgUnicode)
```

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


