---
title: "CalendarRecurrence.CalendarRecurrence"
second_title: "Aspose.Email для .NET справка по API"
description: "Конструктор CalendarRecurrence. Инициализирует новый пустой экземпляр класса CalendarRecurrence"
type: docs
weight: 10
url: /ru/net/aspose.email.calendar.recurrences/calendarrecurrence/calendarrecurrence/
---
## CalendarRecurrence() {#constructor}

Инициализирует новый пустой экземпляр класса [`CalendarRecurrence`](../).

```csharp
public CalendarRecurrence()
```

## Замечания

Установите [`StartDate`](../startdate/) и добавьте хотя бы одно правило в [`RRules`](../rrules/) перед генерацией событий.

### См. также

* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)

---

## CalendarRecurrence(string) {#constructor_1}

Инициализирует новый экземпляр класса [`CalendarRecurrence`](../) из шаблона повторения iCalendar.

```csharp
public CalendarRecurrence(string pattern)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| pattern | String | Текст iCalendar для разбора, который может содержать строки DTSTART, RRULE, EXRULE, RDATE и EXDATE. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *pattern* равно `null`. |

## Примеры

[C#]

```csharp
var recurrence = new CalendarRecurrence(
    "DTSTART:20261103T090000Z\r\nRRULE:FREQ=WEEKLY;INTERVAL=2;BYDAY=TU");
```

### См. также

* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)


