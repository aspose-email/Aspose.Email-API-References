---
title: AppointmentFormattingOptions.OrganizerFormat
second_title: Aspose.Email for .NET API Reference
description: AppointmentFormattingOptions property. Gets or sets the template for the organizer
type: docs
weight: 80
url: /net/aspose.email.calendar/appointmentformattingoptions/organizerformat/
---
## AppointmentFormattingOptions.OrganizerFormat property

Gets or sets the template for the organizer.

```csharp
public string OrganizerFormat { get; set; }
```

### Property Value

A composite format string in which `{0}` is replaced by the organizer. The plain-text default is `Organizer: {0}`.

## Remarks

The organizer template should contain a single index placeholder `{0}` which will be replaced with the organizer's email address. Set to `null` or an empty string to use the default.

### See Also

* class [AppointmentFormattingOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentformattingoptions/)
* assembly [Aspose.Email](../../../)


