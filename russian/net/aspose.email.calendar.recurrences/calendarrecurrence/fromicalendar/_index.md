---
title: "CalendarRecurrence.FromiCalendar"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод CalendarRecurrence. Создаёт повторение из шаблона повторения iCalendar"
type: docs
weight: 20
url: /ru/net/aspose.email.calendar.recurrences/calendarrecurrence/fromicalendar/
---
## CalendarRecurrence.FromiCalendar method

Создаёт повторение из шаблона повторения iCalendar.

```csharp
public static CalendarRecurrence FromiCalendar(string pattern)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| pattern | String | Текст iCalendar для разбора, который может содержать строки DTSTART, RRULE, EXRULE, RDATE и EXDATE. |

### Возвращаемое значение

[`CalendarRecurrence`](../), который описывается текстом.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *pattern* равно `null`. |

## Замечания

Этот метод делает то же самое, что и [`CalendarRecurrence`](../calendarrecurrence/), и читается лучше, когда повторение построено в одном выражении.

### См. также

* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)


