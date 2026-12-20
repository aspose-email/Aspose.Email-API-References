---
title: "RecurrencePattern.op_Explicit"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод RecurrencePattern. Преобразует строковое представление правила повторения в формате iCalendar в объект RecurrencePattern"
type: docs
weight: 60
url: /ru/net/aspose.email.calendar.recurrences/recurrencepattern/op_explicit/
---
## RecurrencePattern Explicit operator

Преобразует строковое представление правила повторения в формате iCalendar в [`RecurrencePattern`](../).

```csharp
public static explicit operator RecurrencePattern(string value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| value | String | Правило повторения iCalendar для разбора, например "FREQ=DAILY;COUNT=10". |

### Возвращаемое значение

Шаблон, описываемый правилом, или `null`, когда *value* равно `null` или пусто.

## Замечания

Тип результата соответствует частоте правила, поэтому недельное правило возвращает [`WeeklyRecurrencePattern`](../../weeklyrecurrencepattern/).

## Примеры

[C#]

```csharp
appointment.Recurrence = (RecurrencePattern)"FREQ=DAILY;COUNT=10";
```

### См. также

* class [RecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencepattern/)
* assembly [Aspose.Email](../../../)


