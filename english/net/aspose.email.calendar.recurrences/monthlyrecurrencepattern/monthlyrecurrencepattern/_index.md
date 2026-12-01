---
title: MonthlyRecurrencePattern.MonthlyRecurrencePattern
second_title: Aspose.Email for .NET API Reference
description: MonthlyRecurrencePattern constructor. Initializes a new instance of the MonthlyRecurrencePattern class with no day selected
type: docs
weight: 10
url: /net/aspose.email.calendar.recurrences/monthlyrecurrencepattern/monthlyrecurrencepattern/
---
## MonthlyRecurrencePattern() {#constructor}

Initializes a new instance of the [`MonthlyRecurrencePattern`](../) class with no day selected.

```csharp
public MonthlyRecurrencePattern()
```

## Remarks

Set either [`StartOffset`](../startoffset/), or [`StartPosition`](../startposition/) together with [`StartDay`](../startday/), on the new instance to say which day of the month the event falls on.

### See Also

* class [MonthlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../monthlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)

---

## MonthlyRecurrencePattern(int, int) {#constructor_2}

Initializes a new instance of the [`MonthlyRecurrencePattern`](../) class that repeats on a day picked by date.

```csharp
public MonthlyRecurrencePattern(int startOffset, int interval)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startOffset | Int32 | The day of the month, from 1 to 31, or from -1 to -31 to count back from the end of the month. |
| interval | Int32 | The number of months between two occurrences. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | *interval* is negative. |

### See Also

* class [MonthlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../monthlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)

---

## MonthlyRecurrencePattern(DayPosition, CalendarDay, int) {#constructor_1}

Initializes a new instance of the [`MonthlyRecurrencePattern`](../) class that repeats on a day picked by its position in the month.

```csharp
public MonthlyRecurrencePattern(DayPosition startPosition, CalendarDay startDay, int interval)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startPosition | DayPosition | Which occurrence of the day within the month the event falls on. |
| startDay | CalendarDay | The day of the week, or a group of days such as WeekDay. |
| interval | Int32 | The number of months between two occurrences. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | *interval* is negative. |

### See Also

* enum [DayPosition](../../dayposition/)
* enum [CalendarDay](../../calendarday/)
* class [MonthlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../monthlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)


