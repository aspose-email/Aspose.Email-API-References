---
title: "Перечисление MapiCalendarRecurrencePatternType"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Mapi.MapiCalendarRecurrencePatternType. Определяет тип шаблона повторения"
type: docs
weight: 17010
url: /ru/net/aspose.email.mapi/mapicalendarrecurrencepatterntype/
---
## MapiCalendarRecurrencePatternType enumeration

Определяет тип шаблона повторения.

```csharp
public enum MapiCalendarRecurrencePatternType
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| Day | `0` | Событие имеет ежедневное повторение. |
| Week | `1` | Событие имеет еженедельное повторение. |
| Month | `2` | Событие имеет ежемесячное повторение. |
| MonthEnd | `4` | Событие происходит в последний день месяца. |
| MonthNth | `3` | Событие происходит в N‑й будний день месяца. |
| HjMonth | `10` | Событие имеет ежемесячное повторение по исламскому календарю. |
| HjMonthNth | `11` | Событие происходит в N‑й будний день месяца по исламскому календарю. |
| HjMonthEnd | `12` | Событие происходит в последний день месяца по исламскому календарю. |

## Замечания

Это перечисление определяет различные типы шаблонов повторения, поддерживаемые элементами календаря MAPI, включая ежедневные, еженедельные, ежемесячные и годовые шаблоны. Некоторые шаблоны поддерживают как григорианскую, так и исламскую календарные системы (например, HjMonth для исламского ежемесячного повторения). Тип шаблона определяет, какие свойства имеют смысл в соответствующей реализации [`MapiCalendarRecurrencePattern`](../mapicalendarrecurrencepattern/).

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


