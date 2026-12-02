---
title: CalendarReader.NextEvent
second_title: Aspose.Email for .NET API Reference
description: CalendarReader method. Reads the next event and makes it available in Current
type: docs
weight: 80
url: /net/aspose.email.calendar/calendarreader/nextevent/
---
## CalendarReader.NextEvent method

Reads the next event and makes it available in `Current`.

```csharp
public bool NextEvent()
```

### Return Value

`true` if an event was read and can be taken from [`Current`](../current/); `false` if there are no more events.

## Remarks

The first call reads the event at [`EventIndex`](../../appointmentloadoptions/eventindex/), which makes it possible to skip the events at the beginning of the calendar.

### See Also

* class [CalendarReader](../)
* namespace [Aspose.Email.Calendar](../../calendarreader/)
* assembly [Aspose.Email](../../../)


