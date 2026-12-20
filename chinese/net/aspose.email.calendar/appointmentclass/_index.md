---
title: "枚举 AppointmentClass"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.AppointmentClass 枚举。定义事件的访问分类，即 iCalendar CLASS 属性。"
type: docs
weight: 430
url: /zh/net/aspose.email.calendar/appointmentclass/
---
## AppointmentClass enumeration

定义事件的访问分类（iCalendar CLASS 属性）。

```csharp
public enum AppointmentClass
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| NotDefined | `-1` | 未设置分类。日历应用程序可能使用其默认行为。 |
| Public | `0` | 公开访问。事件对所有具有日历访问权限的用户可见。 |
| Private | `1` | 私有访问。事件是私密的，可能仅限特定用户。 |
| Confidential | `2` | 机密访问。事件是机密的，访问可能受到严格限制。 |

## 备注

这些值指定谁可以在日历中查看或访问事件。使用 [`Class`](../appointment/class/) 属性来设置约会的分类。

CLASS 属性是 iCalendar 标准 (RFC 5545) 的一部分，日历应用程序使用它来确定事件的访问控制。

## 示例

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);
appointment.Class = AppointmentClass.Private;
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


