---
title: YearlyRecurrencePattern.YearlyRecurrencePattern
second_title: Aspose.Email for .NET API Reference
description: YearlyRecurrencePattern constructor. Initializes a new instance of the YearlyRecurrencePattern class with no month and no day selected
type: docs
weight: 10
url: /net/aspose.email.calendar.recurrences/yearlyrecurrencepattern/yearlyrecurrencepattern/
---
## YearlyRecurrencePattern() {#constructor}

Initializes a new instance of the [`YearlyRecurrencePattern`](../) class with no month and no day selected.

```csharp
public YearlyRecurrencePattern()
```

## Remarks

Set [`StartMonth`](../startmonth/) and then either [`StartOffset`](../startoffset/), or [`StartPosition`](../startposition/) together with [`StartDay`](../startday/), on the new instance.

### See Also

* class [YearlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../yearlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)

---

## YearlyRecurrencePattern(int, CalendarMonth) {#constructor_2}

Initializes a new instance of the [`YearlyRecurrencePattern`](../) class that repeats on a day picked by date.

```csharp
public YearlyRecurrencePattern(int startOffset, CalendarMonth startMonth)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startOffset | Int32 | The day of the month, from 1 to 31, or from -1 to -31 to count back from the end of the month. |
| startMonth | CalendarMonth | The month the event falls in. |

### See Also

* enum [CalendarMonth](../../calendarmonth/)
* class [YearlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../yearlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)

---

## YearlyRecurrencePattern(CalendarDay, CalendarMonth, DayPosition) {#constructor_1}

Initializes a new instance of the [`YearlyRecurrencePattern`](../) class that repeats on a day picked by its position in the month.

```csharp
public YearlyRecurrencePattern(CalendarDay startDay, CalendarMonth startMonth, 
    DayPosition startPosition)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startDay | CalendarDay | The day of the week, or a group of days such as WeekDay. |
| startMonth | CalendarMonth | The month the event falls in. |
| startPosition | DayPosition | Which occurrence of the day within that month the event falls on. |

### See Also

* enum [CalendarDay](../../calendarday/)
* enum [CalendarMonth](../../calendarmonth/)
* enum [DayPosition](../../dayposition/)
* class [YearlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../yearlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)


