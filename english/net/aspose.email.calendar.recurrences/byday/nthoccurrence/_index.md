---
title: ByDay.NthOccurrence
second_title: Aspose.Email for .NET API Reference
description: ByDay property. Gets or sets the nth occurrence of the day of the week
type: docs
weight: 40
url: /net/aspose.email.calendar.recurrences/byday/nthoccurrence/
---
## ByDay.NthOccurrence property

Gets or sets the nth occurrence of the day of the week.

```csharp
public int NthOccurrence { get; set; }
```

### Property Value

The occurrence of the day of the week, from -53 to 53; 0 means all occurrences.

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | The value assigned is less than -53 or greater than 53. |

## Remarks

Valid range for this property is from -53 to 53.

Positive values represent the Nth occurrence from the beginning of the period, for example NthOccurrence = 1 represents the 1st occurrence of the day of the week.

Negative values represent the Nth occurrence from the end of the period, for example NthOccurrence = -1 represents the last occurrence of the day of the week.

When NthOccurrence is zero, it represents all occurrences of the specified day of the week. For example, BYDAY=MO has NthOccurrence zero and represents all Mondays in the set.

### See Also

* class [ByDay](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../byday/)
* assembly [Aspose.Email](../../../)


