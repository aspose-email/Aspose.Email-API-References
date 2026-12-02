---
title: Enum ReminderRelated
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.ReminderRelated enum. Defines whether a relative reminder trigger is measured from the start or from the end of the event
type: docs
weight: 850
url: /net/aspose.email.calendar/reminderrelated/
---
## ReminderRelated enumeration

Defines whether a relative reminder trigger is measured from the start or from the end of the event.

```csharp
public enum ReminderRelated
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| Start | `0` | The trigger is relative to the start of the event. Use with negative durations to trigger before the event. |
| End | `1` | The trigger is relative to the end of the event. Use with positive durations to trigger after the event. |

## Remarks

Use this enumeration with [`ReminderTrigger`](../remindertrigger/) to specify whether a reminder should trigger relative to the beginning or the end of an event.

For example, to trigger a reminder 15 minutes before a meeting starts, use Start with a negative duration. To trigger 10 minutes after a meeting ends, use End with a positive duration.

## Examples

[C#]

```csharp
// Trigger 15 minutes before the meeting starts
var trigger = new ReminderTrigger(new ReminderDuration(new TimeSpan(0, -15, 0)), ReminderRelated.Start);

// Trigger 10 minutes after the meeting ends
var trigger = new ReminderTrigger(new ReminderDuration(new TimeSpan(0, 10, 0)), ReminderRelated.End);
```

### See Also

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


