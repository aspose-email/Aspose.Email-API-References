---
title: ByDayCollection.Add
second_title: Aspose.Email for .NET API Reference
description: ByDayCollection method. Adds a ByDay to the collection
type: docs
weight: 10
url: /net/aspose.email.calendar.recurrences/bydaycollection/add/
---
## Add(ByDay) {#add}

Adds a [`ByDay`](../../byday/) to the collection.

```csharp
public int Add(ByDay byDay)
```

| Parameter | Type | Description |
| --- | --- | --- |
| byDay | ByDay | The item to add to the collection. |

### Return Value

The zero-based index of the newly added item.

## Remarks

This overload hides Add so that the index of the new item is returned.

### See Also

* class [ByDay](../../byday/)
* class [ByDayCollection](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../bydaycollection/)
* assembly [Aspose.Email](../../../)

---

## Add(DayOfWeek) {#add_2}

Creates a [`ByDay`](../../byday/) that represents all occurrences of the specified day of the week and adds it to the collection.

```csharp
public int Add(DayOfWeek dayOfWeek)
```

| Parameter | Type | Description |
| --- | --- | --- |
| dayOfWeek | DayOfWeek | A day of the week. |

### Return Value

The zero-based index of the newly added item.

## Examples

[C#]

```csharp
// Every Monday and every Thursday of the period
rule.ByDay.Add(DayOfWeek.Monday);
rule.ByDay.Add(DayOfWeek.Thursday);
```

### See Also

* class [ByDayCollection](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../bydaycollection/)
* assembly [Aspose.Email](../../../)

---

## Add(int, DayOfWeek) {#add_1}

Creates a [`ByDay`](../../byday/) for the specified occurrence of a day of the week and adds it to the collection.

```csharp
public int Add(int nthOccurrence, DayOfWeek dayOfWeek)
```

| Parameter | Type | Description |
| --- | --- | --- |
| nthOccurrence | Int32 | The occurrence of the day of the week, from -53 to 53; 0 means all occurrences. |
| dayOfWeek | DayOfWeek | A day of the week. |

### Return Value

The zero-based index of the newly added item.

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | *nthOccurrence* is less than -53 or greater than 53. |

### See Also

* class [ByDayCollection](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../bydaycollection/)
* assembly [Aspose.Email](../../../)


