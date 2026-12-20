---
title: "枚举 MhtFormatOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.MhtFormatOptions 枚举。定义将消息保存为 MHTML 的选项。可以组合这些值"
type: docs
weight: 18070
url: /zh/net/aspose.email/mhtformatoptions/
---
## MhtFormatOptions enumeration

定义将消息保存为 MHTML 的选项。可以组合这些值。

```csharp
[Flags]
public enum MhtFormatOptions
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 无选项。 |
| WriteHeader | `1` | 在正文上方写入消息的标头。 |
| WriteOutlineAttachments | `2` | 在标头中写入附件列表。 |
| WriteCompleteEmailAddress | `4` | 在所有标头中写入完整的电子邮件地址，而不仅仅是显示名称。 |
| NoEncodeCharacters | `8` | 不要对正文字符应用传输编码。 |
| HideExtraPrintHeader | `10` | 隐藏页面标题。 |
| WriteCompleteToEmailAddress | `20` | 在 `To` 标头中写入完整的电子邮件地址，而不仅仅是显示名称。 |
| WriteCompleteFromEmailAddress | `40` | 在 `From` 标头中写入完整的电子邮件地址，而不仅仅是显示名称。 |
| WriteCompleteCcEmailAddress | `80` | 在 `Cc` 标头中写入完整的电子邮件地址，而不仅仅是显示名称。 |
| WriteCompleteBccEmailAddress | `100` | 在 `Bcc` 标头中写入完整的电子邮件地址，而不仅仅是显示名称。 |
| RenderCalendarEvent | `200` | 写入消息携带的日历事件的详细信息。 |
| SkipByteOrderMarkInBody | `400` | 不要在正文开头写入字节顺序标记 (BOM)。 |
| RenderVCardInfo | `800` | 写入消息携带的 vCard 的详细信息。 |
| DisplayAsOutlook | `1000` | 按照 Outlook 显示的方式写入 `From` 标头。 |
| RenderTaskFields | `2000` | 写入任务的字段。 |

### 另请参见

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


