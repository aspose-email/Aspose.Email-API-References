---
title: "WeeklyRecurrencePattern.StartDays"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство WeeklyRecurrencePattern. Получает или задает дни недели, на которые попадает событие"
type: docs
weight: 20
url: /ru/net/aspose.email.calendar.recurrences/weeklyrecurrencepattern/startdays/
---
## WeeklyRecurrencePattern.StartDays property

Получает или задает дни недели, в которые происходит событие.

```csharp
public CalendarDay[] StartDays { get; set; }
```

### Property Value

Массив значений [`CalendarDay`](../../calendarday/), или `null`, чтобы повторять в тот же день недели, что и первое событие.

## Замечания

Дни записываются в свойство iCalendar BYDAY. Коллективное значение, такое как WeekDay, заменяет остальные элементы массива, поскольку уже представляет группу дней.

### См. также

* enum [CalendarDay](../../calendarday/)
* class [WeeklyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../weeklyrecurrencepattern/)
* assembly [Aspose.Email](../../../)


