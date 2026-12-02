---
title: Appointment.SequenceId
second_title: Aspose.Email for .NET API Reference
description: Appointment property. Gets the revision sequence number of the event the iCalendar SEQUENCE property as read from the source
type: docs
weight: 250
url: /net/aspose.email.calendar/appointment/sequenceid/
---
## Appointment.SequenceId property

Gets the revision sequence number of the event (the iCalendar SEQUENCE property), as read from the source.

```csharp
public string SequenceId { get; }
```

### Property Value

The revision number of the event, as a string, or `null` when the source had none.

### Exceptions

| exception | condition |
| --- | --- |
| FormatException | The value read from the source is not a number. |

## Remarks

The property is read-only for callers; the number written to a file or a message is chosen by the save options or by the overload of [`RequestApointment`](../requestapointment/) that takes a sequence number.

### See Also

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


