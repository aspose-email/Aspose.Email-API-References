---
title: "类 FollowUpOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.FollowUpOptions 类。消息标记的后续设置，包括日期、提醒、类别和投票按钮"
type: docs
weight: 16720
url: /zh/net/aspose.email.mapi/followupoptions/
---
## FollowUpOptions class

消息的跟进设置：标记、日期、提醒、类别和投票按钮。

```csharp
public sealed class FollowUpOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [FollowUpOptions](followupoptions/#constructor)() | 初始化 `FollowUpOptions` 类的新实例。 |
| [FollowUpOptions](followupoptions/#constructor_1)(string) | 使用请求的操作初始化 `FollowUpOptions` 类的新实例。 |
| [FollowUpOptions](followupoptions/#constructor_2)(string, DateTime, DateTime) | 使用请求的操作及其日期初始化 `FollowUpOptions` 类的新实例。 |
| [FollowUpOptions](followupoptions/#constructor_3)(string, DateTime, DateTime, DateTime) | 使用请求的操作、其日期和提醒初始化 `FollowUpOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Categories](../../aspose.email.mapi/followupoptions/categories/) { get; set; } | 获取或设置类别，使用分号 (`;`) 分隔。 |
| [CodePage](../../aspose.email.mapi/followupoptions/codepage/) { get; set; } | 获取或设置用于在 ANSI 消息中编码选项字符串的代码页。 |
| [DueDate](../../aspose.email.mapi/followupoptions/duedate/) { get; set; } | 获取或设置后续事项的截止日期。 |
| [FlagRequest](../../aspose.email.mapi/followupoptions/flagrequest/) { get; set; } | 获取或设置 Outlook 在标记上显示的请求操作，例如 `Follow up`。 |
| [IsCompleted](../../aspose.email.mapi/followupoptions/iscompleted/) { get; } | 获取一个值，指示标记是否已标记为已完成。 |
| [RecipientsFlagRequest](../../aspose.email.mapi/followupoptions/recipientsflagrequest/) { get; set; } | 获取或设置收件人在标记上看到的请求操作。 |
| [RecipientsReminderTime](../../aspose.email.mapi/followupoptions/recipientsremindertime/) { get; set; } | 获取或设置收件人收到提醒的日期和时间。 |
| [ReminderTime](../../aspose.email.mapi/followupoptions/remindertime/) { get; set; } | 获取或设置提醒的日期和时间。 |
| [StartDate](../../aspose.email.mapi/followupoptions/startdate/) { get; set; } | 获取或设置后续事项的开始日期。 |
| [VotingButtons](../../aspose.email.mapi/followupoptions/votingbuttons/) { get; set; } | 获取或设置投票按钮的文本，使用分号 (`;`) 分隔。 |

## 备注

填充实例并将其传递给 [`SetOptions`](../followupmanager/setoptions/)，或使用 [`GetOptions`](../followupmanager/getoptions/) 读取消息的设置。

## 示例

以下示例展示了如何使用 FollowUpOptions 为消息配置后续设置。

[C#]

```csharp
// 创建带有标记请求的后续选项
var options = new FollowUpOptions("Follow up on this message")
{
    StartDate = DateTime.Now,
    DueDate = DateTime.Now.AddDays(7),
    ReminderTime = DateTime.Now.AddHours(1),
    Categories = "Important;Work",
    VotingButtons = "Approve;Reject;More Information"
};

// 标记为已完成
options.MarkAsCompleted(true);

// 将选项应用于 MapiMessage
MapiMessage message = MapiMessage.FromFile("message.msg");
FollowUpManager.SetOptions(message, options);

// 保存带有后续设置的消息
message.Save("message_with_options.msg", SaveOptions.DefaultMsgUnicode);
```

[Visual Basic]

```csharp
' Create follow-up options with flag request
Dim options As New FollowUpOptions("Follow up on this message") With {
    .StartDate = DateTime.Now,
    .DueDate = DateTime.Now.AddDays(7),
    .ReminderTime = DateTime.Now.AddHours(1),
    .Categories = "Important;Work",
    .VotingButtons = "Approve;Reject;More Information"
}

' Mark as completed
options.MarkAsCompleted(True)

' Apply options to a MapiMessage
Dim message As MapiMessage = MapiMessage.FromFile("message.msg")
FollowUpManager.SetOptions(message, options)

' Save the message with follow-up settings
message.Save("message_with_options.msg", SaveOptions.DefaultMsgUnicode)
```

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


