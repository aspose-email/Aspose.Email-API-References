---
title: "类 MapiCalendarRecurrencePatternFactory"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiCalendarRecurrencePatternFactory 类。根据 iCalendar 重复规则创建重复模式"
type: docs
weight: 17000
url: /zh/net/aspose.email.mapi/mapicalendarrecurrencepatternfactory/
---
## MapiCalendarRecurrencePatternFactory class

从 iCalendar 循环规则创建循环模式。

```csharp
public static class MapiCalendarRecurrencePatternFactory
```

## 方法

| 名称 | 描述 |
| --- | --- |
| static [FromString](../../aspose.email.mapi/mapicalendarrecurrencepatternfactory/fromstring/)(string) | 根据 iCalendar 重复规则创建重复模式。 |

## 示例

此示例创建一个每周会议，发生在星期一和星期三，共十次。

[C#]

```csharp
var start = new DateTime(2026, 11, 2, 10, 0, 0, DateTimeKind.Utc);
var meeting = new MapiCalendar("Room 1", "Team sync", "Weekly sync-up", start, start.AddHours(1));

string rule = "DTSTART:" + start.ToString("yyyyMMddTHHmmssZ") + "\r\n" +
              "RRULE:FREQ=WEEKLY;BYDAY=MO,WE;COUNT=10";
meeting.Recurrence = new MapiCalendarEventRecurrence
{
    RecurrencePattern = MapiCalendarRecurrencePatternFactory.FromString(rule)
};

meeting.Save("meeting.msg", AppointmentSaveFormat.Msg);
```

[Visual Basic]

```csharp
Dim start = New DateTime(2026, 11, 2, 10, 0, 0, DateTimeKind.Utc)
Dim meeting = New MapiCalendar("Room 1", "Team sync", "Weekly sync-up", start, start.AddHours(1))

Dim rule As String = "DTSTART:" & start.ToString("yyyyMMddTHHmmssZ") & vbCrLf &
                     "RRULE:FREQ=WEEKLY;BYDAY=MO,WE;COUNT=10"
meeting.Recurrence = New MapiCalendarEventRecurrence With {
    .RecurrencePattern = MapiCalendarRecurrencePatternFactory.FromString(rule)
}

meeting.Save("meeting.msg", AppointmentSaveFormat.Msg)
```

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


