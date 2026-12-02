---
title: Class ReminderDuration
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.ReminderDuration class. Represents a length of time used by a reminder trigger or as a repetition interval
type: docs
weight: 840
url: /net/aspose.email.calendar/reminderduration/
---
## ReminderDuration class

Represents a length of time used by a reminder trigger or as a repetition interval.

```csharp
public class ReminderDuration
```

## Constructors

| Name | Description |
| --- | --- |
| [ReminderDuration](reminderduration/)(TimeSpan) | Initializes a new instance of the `ReminderDuration` class. |

## Properties

| Name | Description |
| --- | --- |
| [Duration](../../aspose.email.calendar/reminderduration/duration/) { get; } | Gets the length of time. A negative value means a time before the start or end of the event. |

## Remarks

This class encapsulates a time duration that can be positive or negative. It's primarily used with [`ReminderTrigger`](../remindertrigger/) to specify when a reminder should trigger relative to an event.

Use negative durations to trigger before an event (e.g., 15 minutes before start) and positive durations to trigger after an event (e.g., 10 minutes after end).

## Examples

[C#]

```csharp
// 15 minutes before the event starts
var beforeTrigger = new ReminderTrigger(
    new ReminderDuration(new TimeSpan(0, -15, 0)), 
    ReminderRelated.Start);

// 5 minutes after the event ends
var afterTrigger = new ReminderTrigger(
    new ReminderDuration(new TimeSpan(0, 5, 0)), 
    ReminderRelated.End);
```

### See Also

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


