---
title: CalendarReader.LoadAsMultiple
second_title: Aspose.Email for .NET API Reference
description: CalendarReader method. Reads all events of the calendar
type: docs
weight: 70
url: /net/aspose.email.calendar/calendarreader/loadasmultiple/
---
## CalendarReader.LoadAsMultiple method

Reads all events of the calendar.

```csharp
public List<Appointment> LoadAsMultiple()
```

### Return Value

The events, in the order they appear in the calendar.

## Remarks

Reading starts from the first event regardless of [`EventIndex`](../../appointmentloadoptions/eventindex/), and the position used by [`NextEvent`](../nextevent/) does not change, so the two ways of reading can be mixed.

## Examples

[C#]

```csharp
var reader = new CalendarReader("US-Holidays.ics");
List<Appointment> appointments = reader.LoadAsMultiple();
```

### See Also

* class [Appointment](../../appointment/)
* class [CalendarReader](../)
* namespace [Aspose.Email.Calendar](../../calendarreader/)
* assembly [Aspose.Email](../../../)


