---
title: "CalendarReader.LoadAsMultiple"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод CalendarReader. Считывает все события календаря."
type: docs
weight: 70
url: /ru/net/aspose.email.calendar/calendarreader/loadasmultiple/
---
## CalendarReader.LoadAsMultiple method

Читает все события календаря.

```csharp
public List<Appointment> LoadAsMultiple()
```

### Возвращаемое значение

События в том порядке, в котором они находятся в календаре.

## Замечания

Чтение начинается с первого события независимо от [`EventIndex`](../../appointmentloadoptions/eventindex/), и позиция, используемая [`NextEvent`](../nextevent/), не меняется, поэтому оба способа чтения можно комбинировать.

## Примеры

[C#]

```csharp
var reader = new CalendarReader("US-Holidays.ics");
List<Appointment> appointments = reader.LoadAsMultiple();
```

### См. также

* class [Appointment](../../appointment/)
* class [CalendarReader](../)
* namespace [Aspose.Email.Calendar](../../calendarreader/)
* assembly [Aspose.Email](../../../)


