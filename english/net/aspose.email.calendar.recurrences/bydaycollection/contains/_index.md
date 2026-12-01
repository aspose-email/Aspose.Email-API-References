---
title: ByDayCollection.Contains
second_title: Aspose.Email for .NET API Reference
description: ByDayCollection method. Returns a value indicating whether the specified day of the week is present in the collection
type: docs
weight: 20
url: /net/aspose.email.calendar.recurrences/bydaycollection/contains/
---
## ByDayCollection.Contains method

Returns a value indicating whether the specified day of the week is present in the collection.

```csharp
public bool Contains(DayOfWeek dayOfWeek)
```

| Parameter | Type | Description |
| --- | --- | --- |
| dayOfWeek | DayOfWeek | The DayOfWeek to look for. |

### Return Value

`true` if an item for that day of the week exists within this collection; otherwise, `false`.

## Remarks

Only the day of the week is compared, so the item is found whatever its [`NthOccurrence`](../../byday/nthoccurrence/) is.

### See Also

* class [ByDayCollection](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../bydaycollection/)
* assembly [Aspose.Email](../../../)


