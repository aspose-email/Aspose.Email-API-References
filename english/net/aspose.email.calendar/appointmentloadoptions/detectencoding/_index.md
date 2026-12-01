---
title: AppointmentLoadOptions.DetectEncoding
second_title: Aspose.Email for .NET API Reference
description: AppointmentLoadOptions property. Gets or sets whether to detect the text encoding of the data from its byte order mark BOM. The default is false
type: docs
weight: 30
url: /net/aspose.email.calendar/appointmentloadoptions/detectencoding/
---
## AppointmentLoadOptions.DetectEncoding property

Gets or sets whether to detect the text encoding of the data from its byte order mark (BOM). The default is `false`.

```csharp
public bool DetectEncoding { get; set; }
```

### Property Value

`true` to take the encoding from the byte order mark; `false` to read the data as UTF-8.

## Remarks

Enable this option for files saved in a Unicode encoding other than UTF-8, such as UTF-16, so that non-ASCII characters in the subject, description or location are read correctly.

### See Also

* class [AppointmentLoadOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentloadoptions/)
* assembly [Aspose.Email](../../../)


