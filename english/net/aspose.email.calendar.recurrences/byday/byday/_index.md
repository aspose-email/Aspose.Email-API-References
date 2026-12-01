---
title: ByDay.ByDay
second_title: Aspose.Email for .NET API Reference
description: ByDay constructor. Initializes a new instance of the ByDay class that represents all occurrences of the specified day of the week
type: docs
weight: 10
url: /net/aspose.email.calendar.recurrences/byday/byday/
---
## ByDay(DayOfWeek) {#constructor_1}

Initializes a new instance of the [`ByDay`](../) class that represents all occurrences of the specified day of the week.

```csharp
public ByDay(DayOfWeek dayOfWeek)
```

| Parameter | Type | Description |
| --- | --- | --- |
| dayOfWeek | DayOfWeek | A day of the week. |

## Remarks

[`NthOccurrence`](../nthoccurrence/) is set to 0, so every such day in the period matches.

### See Also

* class [ByDay](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../byday/)
* assembly [Aspose.Email](../../../)

---

## ByDay(int, DayOfWeek) {#constructor}

Initializes a new instance of the [`ByDay`](../) class that represents the specified occurrence of a day of the week.

```csharp
public ByDay(int nthOccurrence, DayOfWeek dayOfWeek)
```

| Parameter | Type | Description |
| --- | --- | --- |
| nthOccurrence | Int32 | The occurrence of the day of the week, from -53 to 53; 0 means all occurrences. |
| dayOfWeek | DayOfWeek | A day of the week. |

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | *nthOccurrence* is less than -53 or greater than 53. |

### See Also

* class [ByDay](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../byday/)
* assembly [Aspose.Email](../../../)


