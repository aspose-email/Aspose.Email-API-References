---
title: RecurrencePattern.op_Explicit
second_title: Aspose.Email for .NET API Reference
description: RecurrencePattern method. Converts the string representation of a recurrence rule in iCalendar format to a RecurrencePattern
type: docs
weight: 60
url: /net/aspose.email.calendar.recurrences/recurrencepattern/op_explicit/
---
## RecurrencePattern Explicit operator

Converts the string representation of a recurrence rule in iCalendar format to a [`RecurrencePattern`](../).

```csharp
public static explicit operator RecurrencePattern(string value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The iCalendar recurrence rule to parse, for example "FREQ=DAILY;COUNT=10". |

### Return Value

The pattern the rule describes, or `null` when *value* is `null` or blank.

## Remarks

The type of the result follows the frequency of the rule, so a weekly rule yields a [`WeeklyRecurrencePattern`](../../weeklyrecurrencepattern/).

## Examples

[C#]

```csharp
appointment.Recurrence = (RecurrencePattern)"FREQ=DAILY;COUNT=10";
```

### See Also

* class [RecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencepattern/)
* assembly [Aspose.Email](../../../)


