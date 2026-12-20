---
title: "枚举 HtmlFormatOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.HtmlFormatOptions 枚举。定义将消息保存为 HTML 的选项。可以组合这些值。"
type: docs
weight: 16400
url: /zh/net/aspose.email/htmlformatoptions/
---
## HtmlFormatOptions enumeration

定义将消息保存为 HTML 的选项。可以组合这些值。

```csharp
[Flags]
public enum HtmlFormatOptions
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 无选项。 |
| WriteHeader | `1` | 在正文上方写入消息的标头。 |
| WriteCompleteEmailAddress | `2` | 在所有标头中写入完整的电子邮件地址，而不仅仅是显示名称。 |
| WriteCompleteToEmailAddress | `4` | 在 `To` 标头中写入完整的电子邮件地址，而不仅仅是显示名称。 |
| WriteCompleteFromEmailAddress | `8` | 在 `From` 标头中写入完整的电子邮件地址，而不仅仅是显示名称。 |
| WriteCompleteCcEmailAddress | `10` | 在 `Cc` 标头中写入完整的电子邮件地址，而不仅仅是显示名称。 |
| WriteCompleteBccEmailAddress | `20` | 在 `Bcc` 标头中写入完整的电子邮件地址，而不仅仅是显示名称。 |
| DisplayAsOutlook | `40` | 按照 Outlook 显示的方式写入 `From` 标头。 |
| RenderCalendarEvent | `80` | 写入消息携带的日历事件的详细信息。 |
| RenderVCardInfo | `100` | 写入消息携带的 vCard 的详细信息。 |
| RenderTaskFields | `200` | 写入任务的字段。 |
| PrintFormat | `400` | 为打印格式化输出。 |

### 另请参见

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


