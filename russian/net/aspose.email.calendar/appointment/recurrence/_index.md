---
title: "Appointment.Recurrence"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство Appointment. Получает или задаёт шаблон повторения события или `null`, если оно не повторяется."
type: docs
weight: 230
url: /ru/net/aspose.email.calendar/appointment/recurrence/
---
## Appointment.Recurrence property

Получает или задает шаблон повторения события, или `null`, если оно не повторяется.

```csharp
public RecurrencePattern Recurrence { get; set; }
```

### Property Value

Шаблон [`RecurrencePattern`](../../../aspose.email.calendar.recurrences/recurrencepattern/), описывающий, как событие повторяется, или `null` для единственного появления.

## Замечания

[`StartDate`](../startdate/) and [`EndDate`](../enddate/) define the first occurrence of the series; the pattern defines the ones that follow.

## Примеры

В этом примере событие повторяется каждую неделю в течение десяти недель.

[C#]

```csharp
// Повторять раз в неделю, всего десять раз.
appointment.Recurrence = new WeeklyRecurrencePattern(10, 1);
```

### См. также

* class [RecurrencePattern](../../../aspose.email.calendar.recurrences/recurrencepattern/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


