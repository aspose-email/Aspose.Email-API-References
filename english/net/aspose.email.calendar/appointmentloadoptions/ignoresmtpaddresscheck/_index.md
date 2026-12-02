---
title: AppointmentLoadOptions.IgnoreSmtpAddressCheck
second_title: Aspose.Email for .NET API Reference
description: AppointmentLoadOptions property. Gets or sets whether to skip the validation of attendee email addresses. When false an attendee address that is not a valid SMTP address causes an exception. The default is true
type: docs
weight: 50
url: /net/aspose.email.calendar/appointmentloadoptions/ignoresmtpaddresscheck/
---
## AppointmentLoadOptions.IgnoreSmtpAddressCheck property

Gets or sets whether to skip the validation of attendee email addresses. When `false`, an attendee address that is not a valid SMTP address causes an exception. The default is `true`.

```csharp
public bool IgnoreSmtpAddressCheck { get; set; }
```

### Property Value

`true` to accept any attendee address as it is stored in the file; `false` to reject addresses that are not valid SMTP addresses.

## Remarks

Keep the default value when loading files produced by other applications, since they may use addresses that are not SMTP ones, for example an Exchange distinguished name or a MAILTO URI with parameters.

### See Also

* class [AppointmentLoadOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentloadoptions/)
* assembly [Aspose.Email](../../../)


