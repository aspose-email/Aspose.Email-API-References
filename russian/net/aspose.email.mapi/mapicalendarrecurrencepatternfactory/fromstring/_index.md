---
title: "MapiCalendarRecurrencePatternFactory.FromString"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiCalendarRecurrencePatternFactory. Создает шаблон повторения из правила повторения iCalendar"
type: docs
weight: 10
url: /ru/net/aspose.email.mapi/mapicalendarrecurrencepatternfactory/fromstring/
---
## MapiCalendarRecurrencePatternFactory.FromString method

Создаёт шаблон повторения из правила повторения iCalendar.

```csharp
public static MapiCalendarRecurrencePattern FromString(string pattern)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| pattern | String | Правило в формате iCalendar: строка `DTSTART`, за которой следует строка `RRULE`, и опционально строки `EXDATE`, например `DTSTART:20261102T100000Z` и `RRULE:FREQ=WEEKLY;BYDAY=MO;COUNT=10`. |

### Возвращаемое значение

Шаблон для первого `RRULE` с датами `EXDATE`, добавленными к его удалённым повторениям; `null`, если *pattern* равно `null` или не содержит `RRULE`.

### См. также

* class [MapiCalendarRecurrencePattern](../../mapicalendarrecurrencepattern/)
* class [MapiCalendarRecurrencePatternFactory](../)
* namespace [Aspose.Email.Mapi](../../mapicalendarrecurrencepatternfactory/)
* assembly [Aspose.Email](../../../)


