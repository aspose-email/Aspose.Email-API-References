---
title: RecurrenceRuleCollection.Add
second_title: Aspose.Email for .NET API Reference
description: RecurrenceRuleCollection method. Creates a new RecurrenceRule adds it to the collection and returns it
type: docs
weight: 10
url: /net/aspose.email.calendar.recurrences/recurrencerulecollection/add/
---
## Add() {#add}

Creates a new [`RecurrenceRule`](../../recurrencerule/), adds it to the collection and returns it.

```csharp
public RecurrenceRule Add()
```

### Return Value

The rule that was added, ready to be configured.

## Remarks

This is the shortest way of adding a rule, since the new rule is both put in the collection and handed back for configuring.

### See Also

* class [RecurrenceRule](../../recurrencerule/)
* class [RecurrenceRuleCollection](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerulecollection/)
* assembly [Aspose.Email](../../../)

---

## Add(RecurrenceRule) {#add_1}

Adds an existing [`RecurrenceRule`](../../recurrencerule/) to the collection.

```csharp
public int Add(RecurrenceRule rule)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rule | RecurrenceRule | The [`RecurrenceRule`](../../recurrencerule/) to add. |

### Return Value

The zero-based index of the newly added item.

## Remarks

This overload hides Add so that the index of the new item is returned.

### See Also

* class [RecurrenceRule](../../recurrencerule/)
* class [RecurrenceRuleCollection](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerulecollection/)
* assembly [Aspose.Email](../../../)


