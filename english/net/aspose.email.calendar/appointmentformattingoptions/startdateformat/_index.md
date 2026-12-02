---
title: AppointmentFormattingOptions.StartDateFormat
second_title: Aspose.Email for .NET API Reference
description: AppointmentFormattingOptions property. Gets or sets the template for the start date and time
type: docs
weight: 90
url: /net/aspose.email.calendar/appointmentformattingoptions/startdateformat/
---
## AppointmentFormattingOptions.StartDateFormat property

Gets or sets the template for the start date and time.

```csharp
public string StartDateFormat { get; set; }
```

### Property Value

A composite format string in which `{0}` is replaced by the start date and time. The plain-text default is `StartTime: {0}`.

## Remarks

The start date template should contain a single index placeholder `{0}` which will be replaced with the appointment's start date and time. Set to `null` or an empty string to use the default.

### See Also

* class [AppointmentFormattingOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentformattingoptions/)
* assembly [Aspose.Email](../../../)


