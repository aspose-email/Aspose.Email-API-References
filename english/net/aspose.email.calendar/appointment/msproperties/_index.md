---
title: Appointment.MSProperties
second_title: Aspose.Email for .NET API Reference
description: Appointment property. Gets the Microsoftspecific properties of the event those whose names start with XMICROSOFT keyed by property name
type: docs
weight: 190
url: /net/aspose.email.calendar/appointment/msproperties/
---
## Appointment.MSProperties property

Gets the Microsoft-specific properties of the event (those whose names start with X-MICROSOFT), keyed by property name.

```csharp
public Dictionary<string, string> MSProperties { get; }
```

### Property Value

A dictionary whose keys are property names, such as "X-MICROSOFT-CDO-ALLDAYEVENT", and whose values are the raw property values read from the calendar.

## Remarks

The properties that have a counterpart in this class, such as [`MicrosoftBusyStatus`](../microsoftbusystatus/) and [`MicrosoftImportance`](../microsoftimportance/), are easier to read and write through those members. Use this dictionary for the extensions that have none.

### See Also

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


