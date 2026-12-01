---
title: AppointmentFormattingOptions.LocationFormat
second_title: Aspose.Email for .NET API Reference
description: AppointmentFormattingOptions property. Gets or sets the template for the location
type: docs
weight: 70
url: /net/aspose.email.calendar/appointmentformattingoptions/locationformat/
---
## AppointmentFormattingOptions.LocationFormat property

Gets or sets the template for the location.

```csharp
public string LocationFormat { get; set; }
```

### Property Value

A composite format string in which `{0}` is replaced by the location. The plain-text default is `Location: {0}`.

## Remarks

The location template should contain a single index placeholder `{0}` which will be replaced with the appointment's location. Set to `null` or an empty string to use the default.

### See Also

* class [AppointmentFormattingOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentformattingoptions/)
* assembly [Aspose.Email](../../../)


