---
title: CalendarRecurrence.GenerateOccurrences
second_title: Aspose.Email for .NET API Reference
description: CalendarRecurrence method. Generates every occurrence of the series from its start date onwards
type: docs
weight: 110
url: /net/aspose.email.calendar.recurrences/calendarrecurrence/generateoccurrences/
---
## GenerateOccurrences() {#generateoccurrences}

Generates every occurrence of the series, from its start date onwards.

```csharp
public DateCollection GenerateOccurrences()
```

### Return Value

A [`DateCollection`](../../datecollection/) with the dates the series falls on, in ascending order.

### Exceptions

| exception | condition |
| --- | --- |
| [AsposeException](../../../aspose.email/asposeexception/) | [`StartDate`](../startdate/) is not set. |

## Remarks

A series that never ends would produce an unbounded number of dates, so generation stops at the end of the year 9000. Use `GenerateOccurrences` or `GenerateOccurrences` to ask for a smaller set.

### See Also

* class [DateCollection](../../datecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)

---

## GenerateOccurrences(int) {#generateoccurrences_1}

Generates the first occurrences of the series, at most the requested number of them.

```csharp
public DateCollection GenerateOccurrences(int nNextOccurrences)
```

| Parameter | Type | Description |
| --- | --- | --- |
| nNextOccurrences | Int32 | The number of occurrences to generate. |

### Return Value

A [`DateCollection`](../../datecollection/) with up to *nNextOccurrences* dates, in ascending order. Fewer are returned when the series ends first.

### Exceptions

| exception | condition |
| --- | --- |
| [AsposeException](../../../aspose.email/asposeexception/) | [`StartDate`](../startdate/) is not set. |
| ArgumentOutOfRangeException | *nNextOccurrences* is less than or equal to zero. |

## Remarks

Use this overload for a series that never ends, where generating every occurrence is not possible.

### See Also

* class [DateCollection](../../datecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)

---

## GenerateOccurrences(DateTime, DateTime) {#generateoccurrences_2}

Generates the occurrences of the series that fall within the specified range of dates.

```csharp
public DateCollection GenerateOccurrences(DateTime rangeStart, DateTime rangeEnd)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rangeStart | DateTime | The first date to consider. |
| rangeEnd | DateTime | The last date to consider. |

### Return Value

A [`DateCollection`](../../datecollection/) with the dates within the range, in ascending order.

### Exceptions

| exception | condition |
| --- | --- |
| [AsposeException](../../../aspose.email/asposeexception/) | [`StartDate`](../startdate/) is not set. |

## Remarks

Use this overload to fill a calendar view, by asking only for the occurrences of the period on screen.

## Examples

[C#]

```csharp
DateCollection dates = recurrence.GenerateOccurrences(
    new DateTime(2026, 11, 1), new DateTime(2026, 11, 30));
```

### See Also

* class [DateCollection](../../datecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)

---

## GenerateOccurrences(DateTime, DateTime, int) {#generateoccurrences_3}

Generates the occurrences of the series that fall within the specified range of dates, at most the requested number of them.

```csharp
public DateCollection GenerateOccurrences(DateTime rangeStart, DateTime rangeEnd, 
    int nNextOccurrences)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rangeStart | DateTime | The first date to consider. |
| rangeEnd | DateTime | The last date to consider. |
| nNextOccurrences | Int32 | The number of occurrences to generate. |

### Return Value

A [`DateCollection`](../../datecollection/) with up to *nNextOccurrences* dates from within the range, in ascending order.

### Exceptions

| exception | condition |
| --- | --- |
| [AsposeException](../../../aspose.email/asposeexception/) | [`StartDate`](../startdate/) is not set. |
| ArgumentOutOfRangeException | *nNextOccurrences* is less than or equal to zero. |

### See Also

* class [DateCollection](../../datecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)


