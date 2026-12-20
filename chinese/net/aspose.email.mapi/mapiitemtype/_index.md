---
title: "枚举 MapiItemType"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiItemType 枚举。定义 Outlook 项目的类型，该类型决定 ToMapiMessageItem 将其转换为何种类。"
type: docs
weight: 17370
url: /zh/net/aspose.email.mapi/mapiitemtype/
---
## MapiItemType enumeration

定义 Outlook 项目的类型，该类型决定类 [`ToMapiMessageItem`](../mapimessage/tomapimessageitem/) 将其转换为何种。

```csharp
public enum MapiItemType
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 不受支持的类型；该消息无法转换。 |
| Message | `1` | 电子邮件消息；无需转换。 |
| Contact | `2` | 联系人项。可以转换为 [`MapiContact`](../mapicontact/)。 |
| Calendar | `3` | 日历项。可以转换为 [`MapiCalendar`](../mapicalendar/)。 |
| DistList | `4` | 通讯组列表。可以转换为 [`MapiDistributionList`](../mapidistributionlist/)。 |
| Journal | `5` | 日志条目。可以转换为 [`MapiJournal`](../mapijournal/)。 |
| Note | `6` | 便签。可以转换为 [`MapiNote`](../mapinote/)。 |
| Task | `7` | 任务。可以转换为 [`MapiTask`](../mapitask/)。 |

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


