---
title: AppointmentFormattingOptions.EndDateFormat
second_title: Aspose.Email for .NET API Reference
description: AppointmentFormattingOptions property. Gets or sets the template for the end date and time
type: docs
weight: 50
url: /net/aspose.email.calendar/appointmentformattingoptions/enddateformat/
---
## AppointmentFormattingOptions.EndDateFormat property

Gets or sets the template for the end date and time.

```csharp
public string EndDateFormat { get; set; }
```

### Property Value

A composite format string in which `{0}` is replaced by the end date and time. The plain-text default is `EndTime: {0}`.

## Remarks

The end date template should contain a single index placeholder `{0}` which will be replaced with the appointment's end date and time. Set to `null` or an empty string to use the default.

### See Also

* class [AppointmentFormattingOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentformattingoptions/)
* assembly [Aspose.Email](../../../)


