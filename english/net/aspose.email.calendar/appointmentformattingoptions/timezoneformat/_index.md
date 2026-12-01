---
title: AppointmentFormattingOptions.TimezoneFormat
second_title: Aspose.Email for .NET API Reference
description: AppointmentFormattingOptions property. Gets or sets the template for the time zone
type: docs
weight: 100
url: /net/aspose.email.calendar/appointmentformattingoptions/timezoneformat/
---
## AppointmentFormattingOptions.TimezoneFormat property

Gets or sets the template for the time zone.

```csharp
public string TimezoneFormat { get; set; }
```

### Property Value

A composite format string in which `{0}` is replaced by the time zone. The plain-text default is `Time Zone: {0}`.

## Remarks

The time zone template should contain a single index placeholder `{0}` which will be replaced with the time zone name. Set to `null` or an empty string to use the default.

### See Also

* class [AppointmentFormattingOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentformattingoptions/)
* assembly [Aspose.Email](../../../)


