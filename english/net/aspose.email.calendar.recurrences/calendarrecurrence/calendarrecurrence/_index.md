---
title: CalendarRecurrence.CalendarRecurrence
second_title: Aspose.Email for .NET API Reference
description: CalendarRecurrence constructor. Initializes a new empty instance of the CalendarRecurrence class
type: docs
weight: 10
url: /net/aspose.email.calendar.recurrences/calendarrecurrence/calendarrecurrence/
---
## CalendarRecurrence() {#constructor}

Initializes a new, empty instance of the [`CalendarRecurrence`](../) class.

```csharp
public CalendarRecurrence()
```

## Remarks

Set [`StartDate`](../startdate/) and add at least one rule to [`RRules`](../rrules/) before generating occurrences.

### See Also

* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)

---

## CalendarRecurrence(string) {#constructor_1}

Initializes a new instance of the [`CalendarRecurrence`](../) class from an iCalendar recurrence pattern.

```csharp
public CalendarRecurrence(string pattern)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pattern | String | The iCalendar text to parse, which may hold DTSTART, RRULE, EXRULE, RDATE and EXDATE lines. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *pattern* is `null`. |

## Examples

[C#]

```csharp
var recurrence = new CalendarRecurrence(
    "DTSTART:20261103T090000Z\r\nRRULE:FREQ=WEEKLY;INTERVAL=2;BYDAY=TU");
```

### See Also

* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)


