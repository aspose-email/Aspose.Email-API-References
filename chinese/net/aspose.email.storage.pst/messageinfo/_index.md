---
title: "类 MessageInfo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Storage.Pst.MessageInfo 类。关于 PST 中消息的摘要信息，例如其主题、收件人和消息类，可在不加载整个消息的情况下获取"
type: docs
weight: 19330
url: /zh/net/aspose.email.storage.pst/messageinfo/
---
## MessageInfo class

关于 PST 中邮件的摘要信息，例如主题、收件人和邮件类，可在不加载整封邮件的情况下获取。

```csharp
public sealed class MessageInfo
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MessageInfo](messageinfo/)() | 初始化 `MessageInfo` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [DisplayCC](../../aspose.email.storage.pst/messageinfo/displaycc/) { get; } | 获取抄送收件人的显示名称，如抄送行所示。 |
| [DisplayTo](../../aspose.email.storage.pst/messageinfo/displayto/) { get; } | 获取收件人的显示名称，如收件行所示。 |
| [EntryId](../../aspose.email.storage.pst/messageinfo/entryid/) { get; } | 获取消息的条目 ID，用于在 PST 中标识它。 |
| [EntryIdString](../../aspose.email.storage.pst/messageinfo/entryidstring/) { get; } | 以字符串形式获取消息的条目 ID。 |
| [Importance](../../aspose.email.storage.pst/messageinfo/importance/) { get; } | 获取消息的重要性。 |
| [MessageClass](../../aspose.email.storage.pst/messageinfo/messageclass/) { get; } | 获取消息类，它定义项目的类型，例如电子邮件的 `IPM.Note` 或联系人的 `IPM.Contact`。 |
| [Properties](../../aspose.email.storage.pst/messageinfo/properties/) { get; } | 获取随消息列表读取的消息的 MAPI 属性。 |
| [SenderRepresentativeName](../../aspose.email.storage.pst/messageinfo/senderrepresentativename/) { get; } | 获取代表其发送消息的用户的显示名称（PR_SENT_REPRESENTING_NAME 属性）。 |
| [Sensitivity](../../aspose.email.storage.pst/messageinfo/sensitivity/) { get; } | 获取消息的敏感度。 |
| [Subject](../../aspose.email.storage.pst/messageinfo/subject/) { get; } | 获取邮件主题。 |

## 备注

使用 `PersonalStorage.ExtractMessage` 加载完整邮件，包括正文和附件。

### 另请参见

* namespace [Aspose.Email.Storage.Pst](../../aspose.email.storage.pst/)
* assembly [Aspose.Email](../../)


