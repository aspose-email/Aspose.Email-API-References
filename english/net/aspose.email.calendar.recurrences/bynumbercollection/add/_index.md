---
title: ByNumberCollection.Add
second_title: Aspose.Email for .NET API Reference
description: ByNumberCollection method. Adds a month week day hour minute or second to the collection
type: docs
weight: 10
url: /net/aspose.email.calendar.recurrences/bynumbercollection/add/
---
## Add(int) {#add}

Adds a month, week, day, hour, minute or second to the collection.

```csharp
public int Add(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Int32 | The value to add. |

### Return Value

The zero-based index of the newly added item.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | *value* is outside the valid range for the time unit of this collection. |

## Remarks

The valid range depends on the time unit of the collection. Where the unit allows it, a negative value counts back from the end of the period, so -1 is its last day, month or week.

### See Also

* class [ByNumberCollection](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../bynumbercollection/)
* assembly [Aspose.Email](../../../)

---

## Add(int[]) {#add_2}

Adds several months, weeks, days, hours, minutes or seconds to the collection at once.

```csharp
public void Add(int[] values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | Int32[] | The values to add. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *values* is `null`. |
| ArgumentOutOfRangeException | One of the values is outside the valid range for the time unit of this collection. |

## Remarks

The values are added in order, so the ones before an offending value are kept when the call fails.

### See Also

* class [ByNumberCollection](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../bynumbercollection/)
* assembly [Aspose.Email](../../../)


