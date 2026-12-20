---
title: "枚举 MSImportance"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.MSImportance 枚举。定义事件的重要性，使用 Microsoft Outlook 和 Exchange 的 XMICROSOFTCDOIMPORTANCE 属性"
type: docs
weight: 600
url: /zh/net/aspose.email.calendar/msimportance/
---
## MSImportance enumeration

定义事件的重要性，供 Microsoft Outlook 和 Exchange 使用（X-MICROSOFT-CDO-IMPORTANCE 属性）。

```csharp
public enum MSImportance
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| NotDefined | `-1` | 未设置重要性。未写入 X-MICROSOFT-CDO-IMPORTANCE 属性。 |
| Low | `0` | 低重要性。Outlook 使用低优先级箭头标记该项。 |
| Normal | `1` | 普通重要性。这是事件的常规值，显示时没有优先级标记。 |
| High | `2` | 高重要性。Outlook 使用高优先级感叹号标记该项。 |

## 备注

Outlook 在该项上显示为高优先级或低优先级标记。它不会以任何方式影响事件的调度。

此值仅写入支持 Microsoft 日历扩展的格式，例如为 Outlook 和 Exchange 生成的 ICS 文件以及 MSG 文件。

## 示例

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0),
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);
appointment.MicrosoftImportance = MSImportance.High;
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


