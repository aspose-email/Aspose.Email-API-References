---
title: Class ReminderTrigger
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.ReminderTrigger class. Defines when a reminder triggers at an absolute date and time or at a time relative to the start or end of the event
type: docs
weight: 860
url: /net/aspose.email.calendar/remindertrigger/
---
## ReminderTrigger class

Defines when a reminder triggers: at an absolute date and time, or at a time relative to the start or end of the event.

```csharp
public class ReminderTrigger
```

## Constructors

| Name | Description |
| --- | --- |
| [ReminderTrigger](remindertrigger/#constructor_1)(DateTime) | Initializes a new instance of the `ReminderTrigger` class that triggers at an absolute date and time. |
| [ReminderTrigger](remindertrigger/#constructor)(ReminderDuration, ReminderRelated) | Initializes a new instance of the `ReminderTrigger` class that triggers at a time relative to the event. |

## Properties

| Name | Description |
| --- | --- |
| [DateTime](../../aspose.email.calendar/remindertrigger/datetime/) { get; set; } | Gets or sets the absolute date and time of the trigger. Setting it clears [`Duration`](./duration/); `DateTime.MinValue` means it is not set. |
| [Duration](../../aspose.email.calendar/remindertrigger/duration/) { get; set; } | Gets or sets the time of the trigger relative to the start or end of the event. Setting it clears [`DateTime`](./datetime/). |
| [Related](../../aspose.email.calendar/remindertrigger/related/) { get; set; } | Gets or sets whether [`Duration`](./duration/) is measured from the start or from the end of the event. It is not used with an absolute [`DateTime`](./datetime/). |

## Remarks

This class allows you to specify reminder triggers in two ways:

* [`DateTime`](./datetime/) - Triggers at an absolute point in time
* [`Duration`](./duration/) with [`Related`](./related/) - Triggers relative to the event's start or end time

Use negative durations with Start to trigger before an event, or positive durations with End to trigger after an event.

## Examples

[C#]

```csharp
// Trigger 15 minutes before the event starts
var trigger1 = new ReminderTrigger(new ReminderDuration(new TimeSpan(0, -15, 0)), ReminderRelated.Start);

// Trigger 10 minutes after the event ends
var trigger2 = new ReminderTrigger(new ReminderDuration(new TimeSpan(0, 10, 0)), ReminderRelated.End);

// Trigger at a specific date and time
var trigger3 = new ReminderTrigger(new DateTime(2026, 10, 31, 13, 45, 0));
```

### See Also

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


