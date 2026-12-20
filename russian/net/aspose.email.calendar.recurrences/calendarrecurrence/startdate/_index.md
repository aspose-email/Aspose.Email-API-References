---
title: "CalendarRecurrence.StartDate"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство CalendarRecurrence. Получает или задает дату, с которой начинается серия"
type: docs
weight: 90
url: /ru/net/aspose.email.calendar.recurrences/calendarrecurrence/startdate/
---
## CalendarRecurrence.StartDate property

Получает или задает дату, с которой начинается серия.

```csharp
public DateTime StartDate { get; set; }
```

### Property Value

Дата и время первого события, записываются в свойство iCalendar DTSTART.

## Замечания

Это свойство должно быть задано до генерации повторений, так как правила относительно него. Перегрузки `GenerateOccurrences` бросают [`AsposeException`](../../../aspose.email/asposeexception/), если оно не установлено.

### См. также

* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)


