---
title: "Класс MapiCalendarRecurrencePatternFactory"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiCalendarRecurrencePatternFactory. Создаёт шаблоны повторения из правил повторения iCalendar"
type: docs
weight: 17000
url: /ru/net/aspose.email.mapi/mapicalendarrecurrencepatternfactory/
---
## MapiCalendarRecurrencePatternFactory class

Создаёт шаблоны повторения из правил повторения iCalendar.

```csharp
public static class MapiCalendarRecurrencePatternFactory
```

## Методы

| Имя | Описание |
| --- | --- |
| static [FromString](../../aspose.email.mapi/mapicalendarrecurrencepatternfactory/fromstring/)(string) | Создаёт шаблон повторения из правила повторения iCalendar. |

## Примеры

В этом примере создаётся еженедельная встреча, которая происходит по понедельникам и средам, десять раз.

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

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


