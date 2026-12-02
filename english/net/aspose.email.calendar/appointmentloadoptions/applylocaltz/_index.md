---
title: AppointmentLoadOptions.ApplyLocalTZ
second_title: Aspose.Email for .NET API Reference
description: AppointmentLoadOptions property. Gets or sets whether to convert the start and end times of the event to the local time zone of the computer. The default is false
type: docs
weight: 20
url: /net/aspose.email.calendar/appointmentloadoptions/applylocaltz/
---
## AppointmentLoadOptions.ApplyLocalTZ property

Gets or sets whether to convert the start and end times of the event to the local time zone of the computer. The default is `false`.

```csharp
public bool ApplyLocalTZ { get; set; }
```

### Property Value

`true` to convert the times to the local time zone; `false` to keep them as they are stored in the file.

## Remarks

When this option is `false`, times are returned as they are recorded in the file, which for most calendars means UTC. Enable it to show the event in the time zone of the current machine.

### See Also

* class [AppointmentLoadOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentloadoptions/)
* assembly [Aspose.Email](../../../)


