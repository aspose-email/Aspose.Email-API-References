---
title: "AppointmentLoadOptions.EventIndex"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство AppointmentLoadOptions. Получает или задаёт нулевой индекс события VEVENT, которое следует загрузить, когда календарь содержит несколько событий. Для CalendarReader это индекс первого события для чтения. По умолчанию — 0."
type: docs
weight: 40
url: /ru/net/aspose.email.calendar/appointmentloadoptions/eventindex/
---
## AppointmentLoadOptions.EventIndex property

Получает или задаёт нулевой индекс события (VEVENT), которое следует загрузить, когда календарь содержит несколько событий. Для [`CalendarReader`](../../calendarreader/) это индекс первого события для чтения. По умолчанию — 0.

```csharp
public int EventIndex { get; set; }
```

### Property Value

Нулевой индекс события, которое следует загрузить.

## Замечания

[`Load`](../../appointment/load/) returns a single appointment, so this option selects which event of a multi-event calendar it returns. To read every event of such a calendar, use [`CalendarReader`](../../calendarreader/) instead.

### См. также

* class [AppointmentLoadOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentloadoptions/)
* assembly [Aspose.Email](../../../)


