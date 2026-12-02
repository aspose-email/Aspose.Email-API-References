---
title: Appointment.StartTimeZone
second_title: Aspose.Email for .NET API Reference
description: Appointment property. Gets or sets the time zone of the start of the event
type: docs
weight: 270
url: /net/aspose.email.calendar/appointment/starttimezone/
---
## Appointment.StartTimeZone property

Gets or sets the time zone of the start of the event.

```csharp
public string StartTimeZone { get; set; }
```

### Property Value

The identifier of the time zone [`StartDate`](../startdate/) is expressed in, or `null` when the event carries no time zone.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *value* is `null`. |
| [AsposeException](../../../aspose.email/asposeexception/) | *value* is not a recognized time zone. |

## Remarks

Accepts an IANA time zone name, such as `America/New_York`, or a Windows time zone ID, such as `Eastern Standard Time`. Whichever form is assigned, the identifier is normalized, so the value read back may differ from the one that was set.

Use [`SetTimeZone`](../settimezone/) to set the start and the end time zone at once, or [`ResetTimeZone`](../resettimezone/) to set both to the time zone of the computer.

### See Also

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


