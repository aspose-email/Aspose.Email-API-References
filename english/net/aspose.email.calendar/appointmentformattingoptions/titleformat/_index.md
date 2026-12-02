---
title: AppointmentFormattingOptions.TitleFormat
second_title: Aspose.Email for .NET API Reference
description: AppointmentFormattingOptions property. Gets or sets the template for the title the summary of the appointment
type: docs
weight: 110
url: /net/aspose.email.calendar/appointmentformattingoptions/titleformat/
---
## AppointmentFormattingOptions.TitleFormat property

Gets or sets the template for the title (the summary of the appointment).

```csharp
public string TitleFormat { get; set; }
```

### Property Value

A composite format string in which `{0}` is replaced by the title. The plain-text default is `Title: {0}`.

## Remarks

The title template should contain a single index placeholder `{0}` which will be replaced with the appointment's summary. Set to `null` or an empty string to use the default.

### See Also

* class [AppointmentFormattingOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentformattingoptions/)
* assembly [Aspose.Email](../../../)


