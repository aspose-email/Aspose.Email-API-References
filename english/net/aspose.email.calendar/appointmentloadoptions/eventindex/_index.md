---
title: AppointmentLoadOptions.EventIndex
second_title: Aspose.Email for .NET API Reference
description: AppointmentLoadOptions property. Gets or sets the zerobased index of the event VEVENT to load when the calendar contains several. For CalendarReader it is the index of the first event to read. The default is 0
type: docs
weight: 40
url: /net/aspose.email.calendar/appointmentloadoptions/eventindex/
---
## AppointmentLoadOptions.EventIndex property

Gets or sets the zero-based index of the event (VEVENT) to load when the calendar contains several. For [`CalendarReader`](../../calendarreader/) it is the index of the first event to read. The default is 0.

```csharp
public int EventIndex { get; set; }
```

### Property Value

The zero-based index of the event to load.

## Remarks

[`Load`](../../appointment/load/) returns a single appointment, so this option selects which event of a multi-event calendar it returns. To read every event of such a calendar, use [`CalendarReader`](../../calendarreader/) instead.

### See Also

* class [AppointmentLoadOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentloadoptions/)
* assembly [Aspose.Email](../../../)


